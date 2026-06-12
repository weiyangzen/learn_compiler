# Research: sources/linux/tools/perf/tests/kmod-path.c

## Purpose
This file tests parsing of kernel module paths and classification of module-like DSOs. It verifies module name normalization, compression detection, and cpumode-sensitive module checks.

## Important APIs/data structures
The main data structure is `struct kmod_path` with `kmod`, `comp`, and `name` fields. Tested APIs are `__kmod_path__parse()` and `is_kernel_module()`. The test uses helper macros `T()` for parse cases and `M()` for classification cases.

## Control flow
`test()` parses a path with or without allocated name output, then checks module flag, compression flag, and generated name. `test_is_kernel_module()` checks boolean classification for a path and perf cpumode. `test__kmod_path__parse()` runs cases for `.ko`, `.ko.gz` when zlib is enabled, non-module `.gz`, bracketed module names, vDSO/vsyscall names, and `[kernel.kallsyms]`.

## Dependencies
It depends on DSO path parsing code, perf event cpumode constants, optional `HAVE_ZLIB_SUPPORT`, and the test harness.

## Integration points
The suite is `DEFINE_SUITE("kmod_path__parse", kmod_path__parse)`. It protects symbol and DSO classification paths that distinguish kernel modules from special kernel/user pseudo-DSOs.

## Risks
Expected names normalize dashes to underscores for `.ko` modules and wrap module names in brackets. Changes to naming policy or compression support will change assertions.

## Test/build signals
Failures identify incorrect module detection, compression flag handling, or allocated name generation. Zlib-specific cases are compiled only when supported.
