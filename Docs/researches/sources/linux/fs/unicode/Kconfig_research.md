# Research: sources/linux/fs/unicode/Kconfig

## Purpose
This Kconfig file defines the kernel configuration switches for UTF-8 normalization/casefolding support and its KUnit test module.

## Important APIs/Data Structures
`CONFIG_UNICODE` is a tristate option named "UTF-8 normalization and casefolding support". `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST` is a tristate option for testing and depends on both `UNICODE` and `KUNIT`. The test option defaults to `KUNIT_ALL_TESTS`.

## Control Flow
Kconfig evaluation exposes `UNICODE` as built-in, module, or disabled. The KUnit test option is only visible/selectable when Unicode support and KUnit are enabled; with global KUnit tests enabled, it defaults on.

## Dependencies
The file depends on Kconfig's tristate and dependency language. It names the build-time symbols consumed by the Unicode Makefile and by source-level conditional exports in the Unicode implementation.

## Integration Points
`CONFIG_UNICODE` controls whether the Unicode object and generated data object are built. Filesystems that need normalization/casefolding depend on the resulting exported APIs. `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST` integrates the KUnit test file into the build.

## Risks
If `UNICODE` is modular, the help text notes that the large casefolding table can be a separate loadable module requested only by filesystems that use it. Misconfigured tests will not build unless both `UNICODE` and `KUNIT` are present. The Kconfig file itself does not select filesystem consumers.

## Test/Build Signals
Build signals are `CONFIG_UNICODE=y`, `CONFIG_UNICODE=m`, disabled Unicode builds, and `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST` under KUnit. A useful test signal is that enabling `KUNIT_ALL_TESTS` brings in the normalization suite when Unicode is available.
