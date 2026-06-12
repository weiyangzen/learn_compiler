# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-socket.cpp

## Purpose
Tests `android-cloexec-socket`, enforcing Android close-on-exec guidance: `socket` type flags should include `SOCK_CLOEXEC`.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `socket`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Key macros include `#define SOCK_STREAM 1`, `#define SOCK_DGRAM 2`, `#define __O_CLOEXEC 3`, `#define SOCK_CLOEXEC __O_CLOEXEC`, ... Representative declarations: `int _rc;                    \`; `extern "C" int socket(int domain, int type, int protocol);`; `void a() {`; `void f() {`; `int flag = 3;`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 75 lines, 12 CHECK directives, and 6 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-socket %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 6 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 12 total CHECK lines.
