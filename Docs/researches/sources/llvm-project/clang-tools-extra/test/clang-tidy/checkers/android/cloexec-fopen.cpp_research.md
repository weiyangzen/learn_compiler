# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-fopen.cpp

## Purpose
Tests `android-cloexec-fopen`, enforcing Android close-on-exec guidance: file streams should request close-on-exec through an `e` mode suffix where supported.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `fopen/fdopen/freopen`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Key macros include `#define FILE_OPEN_RO "r"`. Representative declarations: `typedef int FILE;`; `extern "C" FILE *fopen(const char *filename, const char *mode, ...);`; `extern "C" FILE *open(const char *filename, const char *mode, ...);`; `void f() {`; `char *str = "r";`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 57 lines, 14 CHECK directives, and 12 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-fopen %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 2 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 14 total CHECK lines.
