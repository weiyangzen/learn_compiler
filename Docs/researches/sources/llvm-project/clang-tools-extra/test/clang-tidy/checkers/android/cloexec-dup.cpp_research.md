# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-dup.cpp

## Purpose
Tests `android-cloexec-dup`, enforcing Android close-on-exec guidance: `dup`-style descriptor duplication should use close-on-exec forms such as `F_DUPFD_CLOEXEC` or `dup3` when available.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `dup`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Representative declarations: `extern "C" int dup(int oldfd);`; `void f() {`; `int oldfd = 0;`; `namespace i {`; `int dup(int oldfd);`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 31 lines, 4 CHECK directives, and 2 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-dup %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 2 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 4 total CHECK lines.
