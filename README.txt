VOID — PWA package

Included:
- index.html: your existing tested VOID prototype, with PWA metadata added
- manifest.json: installable-app metadata
- sw.js: basic app-shell/offline caching
- icons/: 192px and 512px monochrome VOID icons

Important:
1. A PWA must be served over HTTPS (or localhost); opening index.html directly from your computer is not enough to enable installation/offline caching.
2. This package does not publish the app to the internet. It is ready for deployment to a static HTTPS host.
3. Offline support caches the app shell; live sports data, external services, and any browser-dependent features still require their normal connectivity/support.
4. FamApp balance remains manual entry; this package does not connect to FamApp.
5. Test saved data after deployment. Browser storage can be scoped to the deployed site's origin and is not automatically shared with the local HTML file.
