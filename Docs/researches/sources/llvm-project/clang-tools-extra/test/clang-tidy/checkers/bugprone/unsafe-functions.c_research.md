# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unsafe-functions.c

## Purpose
This file exercises the configurable unsafe/deprecated function matcher for standard, C library, C++ library, and user-specified APIs. It is a narrowly scoped clang-tidy regression input for `bugprone-unsafe-functions`, not production library code.

## Important APIs/Data Structures
- `struct tm`
- `BUFSIZ` macro

## Control Flow
- The `RUN:` prologue invokes `bugprone-unsafe-functions` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 14 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; preprocessor-controlled branches exercise configuration or language-version differences.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c11-or-later -check-suffix=WITH-ANNEX-K %s bugprone-unsafe-functions %t -- -- -D__STDC_LIB_EXT1__=1 -D__STDC_WANT_LIB_EXT1__=1`
- test runner command(s): `%check_clang_tidy -check-suffix=WITHOUT-ANNEX-K %s bugprone-unsafe-functions %t -- -- -U__STDC_LIB_EXT1__   -U__STDC_WANT_LIB_EXT1__`
- test runner command(s): `%check_clang_tidy -check-suffix=WITHOUT-ANNEX-K %s bugprone-unsafe-functions %t -- -- -D__STDC_LIB_EXT1__=1 -U__STDC_WANT_LIB_EXT1__`

## Integration Points
- The direct integration point is the `bugprone-unsafe-functions` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unsafe-functions.c` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-unsafe-functions.ReportMoreUnsafeFunctions`, `bugprone-unsafe-functions.ReportDefaultFunctions`, `__STDC_LIB_EXT1__`, `__STDC_WANT_LIB_EXT1__`, `c11-or-later`.

## Risks
- Changes to `bugprone-unsafe-functions` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 10 `RUN:` line(s) define how lit executes the test.
- 42 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.c` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
