# Research: sources/linux/fs/hfsplus/Kconfig

## Purpose
Defines kernel configuration switches for HFS+ filesystem support and its KUnit tests.

## Important APIs/Data Structures
`CONFIG_HFSPLUS_FS` is a tristate depending on `BLOCK` and selecting `BUFFER_HEAD`, `NLS`, `NLS_UTF8`, and `LEGACY_DIRECT_IO`. `CONFIG_HFSPLUS_KUNIT_TEST` is a tristate gated by `HFSPLUS_FS && KUNIT` and defaulted by `KUNIT_ALL_TESTS`.

## Control Flow
No runtime flow. Kconfig selection controls whether HFS+ objects and optional KUnit test objects are compiled into the kernel, module, or omitted.

## Dependencies
Depends on block-device support and pulls in buffer-head, NLS, UTF-8, and legacy direct-I/O infrastructure needed by the HFS+ implementation.

## Integration Points
The symbols are consumed by `fs/hfsplus/Makefile` to build `hfsplus.o` and `unicode_test.o`. They also determine mount availability for the `hfsplus` filesystem.

## Risks
Selecting legacy direct I/O and buffer-head dependencies reflects older filesystem I/O assumptions. KUnit tests only build when both HFS+ and KUnit are enabled, so normal production builds do not exercise test code.

## Test/Build Signals
Build signals are `CONFIG_HFSPLUS_FS=y/m` producing HFS+ support and `CONFIG_HFSPLUS_KUNIT_TEST=y/m` producing the Unicode KUnit suite.
