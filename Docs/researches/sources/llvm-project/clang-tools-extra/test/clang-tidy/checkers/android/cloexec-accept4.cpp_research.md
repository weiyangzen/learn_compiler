# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-accept4.cpp

## Purpose
Tests `android-cloexec-accept4`, enforcing Android close-on-exec guidance: `accept4` flags should include `SOCK_CLOEXEC`.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `accept4`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Includes: `#include <cstddef>`. Key macros include `#define SOCK_NONBLOCK 1`, `#define __O_CLOEXEC 3`, `#define SOCK_CLOEXEC __O_CLOEXEC`, `#define TEMP_FAILURE_RETRY(exp) \`. Representative declarations: `typedef int socklen_t;`; `struct sockaddr {};`; `int _rc;                    \`; `extern "C" int accept4(int sockfd, struct sockaddr *addr, socklen_t *addrlen, int flags);`; `void a() {`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 67 lines, 8 CHECK directives, and 4 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-accept4 %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 4 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 8 total CHECK lines.
