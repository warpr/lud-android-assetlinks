# lud-android-assetlinks

The static site at https://lud.frob.dev/ that lets Android verify the Lûd app's sign-in callback
as an App Link. It is public so Google's Digital Asset Links service can fetch it.

- `.well-known/assetlinks.json`: grants `app.frob.lud` the links on this host. Its
  `sha256_cert_fingerprints` must list the certificate every installed build is signed with.
- `app/callback/index.html`: the page the browser shows when the app did not take the
  callback `https://lud.frob.dev/app/callback/`, e.g. because it isn't installed or the link isn't
  verified.

The values come from [warpr/lud-android](https://github.com/warpr/lud-android): the package name
(`applicationId` in `app/build.gradle.kts`), the signing certificate, and the callback host and
path (`SignInCallbackActivity` in `app/src/main/AndroidManifest.xml`, `REDIRECT_URI` in
`service/.../signin/SignInFlow.kt`). Change them here when they change there.

## Deploying

GitHub Pages serves the repo root of `main` as-is ("Deploy from a branch", `/ (root)`). `.nojekyll`
turns off Jekyll, which would otherwise leave out `.well-known`. `CNAME` sets the custom domain
`lud.frob.dev`, which has a DNS `CNAME` to `warpr.github.io`.

## Checking

```
curl -i https://lud.frob.dev/.well-known/assetlinks.json
curl "https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://lud.frob.dev&relation=delegate_permission/common.handle_all_urls"
adb shell pm verify-app-links --re-verify app.frob.lud
adb shell pm get-app-links app.frob.lud    # lud.frob.dev: verified
```

To get a certificate fingerprint: `keytool -list -v -keystore <keystore> -alias <alias>`.
