# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-creat.cpp

## Purpose
Tests `android-cloexec-creat`, enforcing Android close-on-exec guidance: `creat` should be replaced or adjusted so the resulting descriptor is close-on-exec.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `creat`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Representative declarations: `typedef int mode_t;`; `extern "C" int creat(const char *path, mode_t, ...);`; `extern "C" int create(const char *path, mode_t, ...);`; `void f() {`; `namespace i {`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 35 lines, 7 CHECK directives, and 5 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-creat %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 2 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 7 total CHECK lines.
