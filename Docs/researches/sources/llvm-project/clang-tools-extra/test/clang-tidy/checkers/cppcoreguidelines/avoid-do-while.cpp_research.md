# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-do-while.cpp

## Purpose
This file exercises detection of do-while loops under the C++ Core Guidelines rule set. It is a narrowly scoped clang-tidy regression input for `cppcoreguidelines-avoid-do-while`, not production library code.

## Important APIs/Data Structures
- `FOO` macro
- `BAR_0` macro
- `BAR_FALSE` macro

## Control Flow
- The `RUN:` prologue invokes `cppcoreguidelines-avoid-do-while` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 3 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; preprocessor-controlled branches exercise configuration or language-version differences.

## Dependencies
- test runner command(s): `%check_clang_tidy -check-suffixes=DEFAULT       %s cppcoreguidelines-avoid-do-while %t`
- test runner command(s): `%check_clang_tidy -check-suffixes=IGNORE-MACROS %s cppcoreguidelines-avoid-do-while %t -- -config='{CheckOptions: {cppcoreguidelines-avoid-do-while.IgnoreMacros: true}}'`

## Integration Points
- The direct integration point is the `cppcoreguidelines-avoid-do-while` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-do-while.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `cppcoreguidelines-avoid-do-while.IgnoreMacros`, `EFAULT`.

## Risks
- Changes to `cppcoreguidelines-avoid-do-while` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 2 `RUN:` line(s) define how lit executes the test.
- 21 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
