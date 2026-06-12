# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unsafe-to-allow-exceptions.cpp

## Purpose
This file exercises warnings for exception-enabling wrappers or annotations that are unsafe under the selected C++ standard mode. It is a narrowly scoped clang-tidy regression input for `bugprone-unsafe-to-allow-exceptions`, not production library code.

## Important APIs/Data Structures
- `struct may_throw`
- `struct no_throw`

## Control Flow
- The `RUN:` prologue invokes `bugprone-unsafe-to-allow-exceptions` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 7 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c++17-or-later %s bugprone-unsafe-to-allow-exceptions %t -- -- -fexceptions`
- test runner command(s): `%check_clang_tidy -std=c++17-or-later -check-suffix=,CUSTOMSWAP %s bugprone-unsafe-to-allow-exceptions %t -- \`
- test runner command(s): `-config="{CheckOptions: { \`

## Integration Points
- The direct integration point is the `bugprone-unsafe-to-allow-exceptions` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unsafe-to-allow-exceptions.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-unsafe-to-allow-exceptions.CheckedSwapFunctions`, `c++17-or-later`.

## Risks
- Changes to `bugprone-unsafe-to-allow-exceptions` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 6 `RUN:` line(s) define how lit executes the test.
- 8 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
