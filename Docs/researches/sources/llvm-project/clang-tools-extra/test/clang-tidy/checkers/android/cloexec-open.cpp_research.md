# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/cloexec-open.cpp

## Purpose
Tests `android-cloexec-open`, enforcing Android close-on-exec guidance: `open` family flags should include `O_CLOEXEC` when statically known.

## Important APIs/Data Structures
Mocks the relevant C/POSIX entry points around `open/open64/openat`, close-on-exec constants, and usually `TEMP_FAILURE_RETRY` or namespace-shadowed functions for negative coverage. Key macros include `#define O_RDWR 1`, `#define O_EXCL 2`, `#define __O_CLOEXEC 3`, `#define O_CLOEXEC __O_CLOEXEC`, ... Representative declarations: `int _rc;                    \`; `extern "C" int open(const char *fn, int flags, ...);`; `extern "C" int open64(const char *fn, int flags, ...);`; `extern "C" int openat(int dirfd, const char *pathname, int flags, ...);`; `void a() {`.

## Control Flow
The test calls the target API with missing close-on-exec flags, checks diagnostic locations and fix-its, then verifies no warnings when flags are already present, flags are not compile-time constants, or similarly named functions are not the global libc APIs. The source has 180 lines, 72 CHECK directives, and 54 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained clang-tidy lit test with local macro and extern declarations; no real Android headers are required. RUN lines: `RUN: %check_clang_tidy %s android-cloexec-open %t`

## Integration Points
Part of the Android clang-tidy module's descriptor-leak prevention suite, validating both matcher scope and textual flag insertion/replacement. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Fix-its must preserve existing flag expressions, varargs, wrappers such as `TEMP_FAILURE_RETRY`, and namespace qualification. Non-constant flags are intentionally left alone to avoid unsafe edits.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 18 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 72 total CHECK lines.
