# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/iomanip.version.compile.pass.cpp

## Purpose
This generated compile-pass test verifies the feature-test macro contract of `<iomanip>`. It checks that quoted string I/O support is advertised only in standards where it belongs and with the expected value.

## Important APIs and data structures
The test targets the preprocessor macro `__cpp_lib_quoted_string_io`, which corresponds to the standard library quoted string I/O facilities in `<iomanip>`. The expected value is `201304L` starting in C++14 and continuing through later modes.

## Control flow
The file includes `<iomanip>` and `test_macros.h`, then branches on `TEST_STD_VER < 14`, `== 14`, `== 17`, `== 20`, `== 23`, and `> 23`. In pre-C++14 mode it rejects any definition of `__cpp_lib_quoted_string_io`; in C++14 and later it requires the macro and compares it to `201304L`.

## Dependencies
The source depends on `<iomanip>`, `test_macros.h`, and the generated support-limits format. It carries `// UNSUPPORTED: no-localization`, so lit skips it when localization support is unavailable.

## Integration points
This file is part of the libc++ support-limits conformance suite and must agree with the macro definitions emitted by `<iomanip>` and `<version>`. Its generated origin means updates should flow through the feature-test macro generator rather than manual edits.

## Risks
The main risk is reporting quoted string I/O in configurations where the localization-dependent header is disabled or incomplete. A stale value would also break downstream feature detection that keys on the exact SD-6 macro value.

## Test/build signals
Compilation passing means `<iomanip>` exposes exactly the expected macro for the selected dialect and localization-enabled configuration. Any mismatch is reported as a compile-time `#error`.
