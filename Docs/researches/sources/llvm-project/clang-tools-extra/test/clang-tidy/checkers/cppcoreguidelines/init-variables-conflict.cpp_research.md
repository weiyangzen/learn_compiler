# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/init-variables-conflict.cpp

## Purpose
This file exercises interactions between cppcoreguidelines-init-variables and language/library contexts where initialization is or is not required. It is a narrowly scoped clang-tidy regression input for `cppcoreguidelines-init-variables`, not production library code.

## Important APIs/Data Structures
- The important surface is the small synthetic declaration set in the file, used only to trigger clang AST patterns.

## Control Flow
- The `RUN:` prologue invokes `cppcoreguidelines-init-variables` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 1 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; replacement output checked with `CHECK-FIXES`; preprocessor-controlled branches exercise configuration or language-version differences.

## Dependencies
- test runner command(s): `%check_clang_tidy %s cppcoreguidelines-init-variables,readability-isolate-declaration %t`

## Integration Points
- The direct integration point is the `cppcoreguidelines-init-variables` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/init-variables-conflict.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `AG`.

## Risks
- Changes to `cppcoreguidelines-init-variables` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Fix-it assertions are sensitive to formatting, token spelling, and macro-expansion boundaries.

## Test/Build Signals
- 1 `RUN:` line(s) define how lit executes the test.
- 7 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
