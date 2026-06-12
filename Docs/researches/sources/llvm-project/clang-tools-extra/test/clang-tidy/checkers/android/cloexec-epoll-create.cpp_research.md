# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-epoll-create.cpp

## Purpose
Tests `android-cloexec-epoll-create`, enforcing Android close-on-exec guidance: `epoll_create` should use `epoll_create1` with `EPOLL_CLOEXEC`.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `epoll_create`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Representative declarations: `extern "C" int epoll_create(int size);`; `void f() {`; `namespace i {`; `int epoll_create(int size);`; `void g() {`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 24 lines, 2 CHECK directives, and 1 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-epoll-create %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 1 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 2 total CHECK lines.
