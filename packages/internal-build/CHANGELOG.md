# @todone/internal-build

## [2.0.0](https://github.com/todone-run/todone/compare/internal-build-v1.0.1...internal-build-v2.0.0) (2026-12-08)


### ⚠ BREAKING CHANGES

* running `todone` without a subcommand no longer defaults to `todone run`; call `todone run` explicitly.
* migrate back off Effect ([#48](https://github.com/todone-run/todone/issues/48))
* merge core and types into main package
* migrate to Effect
* upgrade to node 24

### Features

* merge core and types into main package ([8e4d745](https://github.com/todone-run/todone/commit/8e4d745ebe6dca28a8c7995d64690c6666356f94))
* migrate back off Effect ([#48](https://github.com/todone-run/todone/issues/48)) ([dfa317c](https://github.com/todone-run/todone/commit/dfa317c0799a086652be57f96e12654fb1fe30cf))
* migrate CLI from clipanion to optique ([#153](https://github.com/todone-run/todone/issues/153)) ([74b2b8d](https://github.com/todone-run/todone/commit/74b2b8d1468e5a067dd59b2fd36cafa57420a9df))
* upgrade to node 24 ([ab81303](https://github.com/todone-run/todone/commit/ab81303ed712570b64d54394a0442395abf7b827))


### Bug Fixes

* **deps:** update dependency type-fest to v6 ([#171](https://github.com/todone-run/todone/issues/171)) ([64f67b0](https://github.com/todone-run/todone/commit/64f67b0bc6dd1602c56f19eb9b1cb28f9d1dbde3))
* update package URLs ([#76](https://github.com/todone-run/todone/issues/76)) ([4dac6a1](https://github.com/todone-run/todone/commit/4dac6a19a0f0a684793066c36358a538aae7014f))


### Performance Improvements

* make importing and resolution faster ([#117](https://github.com/todone-run/todone/issues/117)) ([c8b298c](https://github.com/todone-run/todone/commit/c8b298c78ce041bceb6fec59cd2e2748f2f2e87b))
* use native iterable handling ([7f1e14a](https://github.com/todone-run/todone/commit/7f1e14acaf0b4ac70f08b7a4f6f872c087c6321b))


### Code Refactoring

* migrate to Effect ([8844e25](https://github.com/todone-run/todone/commit/8844e2515fcf3b3f49b3880bef151f32b10bca84))

## [1.0.1](https://github.com/cprecioso/todone/compare/internal-build-v1.0.0...internal-build-v1.0.1) (2025-08-03)


### Bug Fixes

* add extension where needed ([69a28c3](https://github.com/cprecioso/todone/commit/69a28c3b4622cb7a0e14c68ec7da1224b892781f))

## [1.0.0](https://github.com/cprecioso/todone/compare/internal-build-v0.3.0...internal-build-v1.0.0) (2025-08-03)


### ⚠ BREAKING CHANGES

* upgrade support to node 22

### Features

* upgrade support to node 22 ([e80077d](https://github.com/cprecioso/todone/commit/e80077da736a61a535adaf37de3bab0bf13fdc0e))

## [0.3.0](https://github.com/cprecioso/todone/compare/internal-build-v0.2.1...internal-build-v0.3.0) (2025-07-22)


### Features

* migrate to node 20 ([f016ec9](https://github.com/cprecioso/todone/commit/f016ec96a55e67a4b0b1625be7fed3dbd65f680c))

## 0.2.1

### Patch Changes

- ddebfb7: Final CI

## 0.2.0

### Minor Changes

- e439883: New implementation
