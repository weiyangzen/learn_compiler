# Research: sources/linux/fs/hfs/Kconfig

## Purpose
`Kconfig` exposes build-time configuration for the legacy HFS filesystem and its KUnit tests.

## Important APIs/data structures
It defines `CONFIG_HFS_FS` as a tristate "Apple Macintosh file system support" option depending on `BLOCK` and selecting `BUFFER_HEAD`, `NLS`, and `LEGACY_DIRECT_IO`. It also defines `CONFIG_HFS_KUNIT_TEST`, a tristate test option depending on `HFS_FS && KUNIT` and defaulting to `KUNIT_ALL_TESTS`.

## Control flow
Kernel configuration selects `HFS_FS` built-in, module, or disabled. If enabled, HFS objects are built by the Makefile. If KUnit and either explicit selection or `KUNIT_ALL_TESTS` enable the test option, HFS KUnit tests are also compiled.

## Dependencies
The runtime filesystem requires block-device support, buffer heads, native language support, and legacy direct I/O. The test option requires KUnit and the filesystem itself.

## Integration points
This file feeds `fs/hfs/Makefile` through `CONFIG_HFS_FS` and `CONFIG_HFS_KUNIT_TEST`. It also points users to HFS filesystem documentation for mount options.

## Risks
Selecting legacy direct I/O and buffer heads reflects old filesystem assumptions; removing those selects without code changes would break build or runtime paths. KUnit tests are explicitly not for production builds.

## Test/build signals
Configuration tests should verify `HFS_FS=m` builds `hfs.ko`, `HFS_FS=y` links built-in objects, and `HFS_KUNIT_TEST` adds `string_test.o` only when KUnit is available.
