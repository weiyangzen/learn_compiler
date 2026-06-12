# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-goto.cpp

## Purpose
This file exercises detection of goto statements while distinguishing ordinary labels and switch constructs. It is a narrowly scoped clang-tidy regression input for `cppcoreguidelines-avoid-goto`, not production library code.

## Important APIs/Data Structures
- `macro_goto_code` macro
- `macro_goto_label` macro
- `macro_goto_jump` macro

## Control Flow
- The `RUN:` prologue invokes `cppcoreguidelines-avoid-goto` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 7 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`.

## Dependencies
- test runner command(s): `%check_clang_tidy -check-suffix=,MACRO %s cppcoreguidelines-avoid-goto %t`
- test runner command(s): `%check_clang_tidy %s cppcoreguidelines-avoid-goto %t -- -config="{CheckOptions: { cppcoreguidelines-avoid-goto.IgnoreMacros: true }}"`

## Integration Points
- The direct integration point is the `cppcoreguidelines-avoid-goto` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-goto.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `cppcoreguidelines-avoid-goto.IgnoreMacros`.

## Risks
- Changes to `cppcoreguidelines-avoid-goto` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 2 `RUN:` line(s) define how lit executes the test.
- 14 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
