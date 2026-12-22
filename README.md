<p align="center">
  <img src="https://raw.githubusercontent.com/teagramhq/.github/main/assets/brand/png/t-primary-256.png" width="128" height="128" alt="Teagram">
</p>

<h1 align="center">lib_storage</h1>

<p align="center">The local storage library of Teagram for Mac.</p>

<p align="center"><a href="https://teagram.io">teagram.io</a> · <a href="https://web.teagram.io">Open Teagram Web</a> · <a href="https://github.com/teagramhq/teagram-server">Server</a> · <a href="https://github.com/teagramhq/teagram-web">Web client</a> · <a href="https://github.com/teagramhq/teagram-desktop">Mac app</a></p>

A fork of [desktop-app/lib_storage](https://github.com/desktop-app/lib_storage), used by [teagram-desktop](https://github.com/teagramhq/teagram-desktop). It differs from upstream in the local cache: the app's checks run on the cache's own queue when it opens and before it is cleared, and a closed cache can be cleared too, for example on sign-out ([compare with upstream](https://github.com/teagramhq/lib_storage/compare/desktop-app:lib_storage:master...master)).

Report bugs in [teagram-desktop](https://github.com/teagramhq/teagram-desktop/issues).

## License

GNU General Public License, version 3 or later, with an exception that permits linking with OpenSSL, as the source files state through the [Desktop App Toolkit legal notice](https://github.com/desktop-app/legal/blob/master/LEGAL). Copyright The Desktop App Toolkit Authors.

## Not affiliated with Telegram

Teagram is an independent project. It is not affiliated with, endorsed by or connected to Telegram. "Telegram" is a trademark of its owner, used here only to describe protocol compatibility.
