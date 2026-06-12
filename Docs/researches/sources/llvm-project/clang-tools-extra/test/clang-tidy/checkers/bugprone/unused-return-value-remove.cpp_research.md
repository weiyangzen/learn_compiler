# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unused-return-value-remove.cpp

## Purpose
This file exercises detection and fix-it behavior for calls whose return values should not be silently discarded. It is a narrowly scoped clang-tidy regression input for `bugprone-unused-return-value`, not production library code.

## Important APIs/Data Structures
- `class InputIt`
- `class T`
- `struct unique_disposable`
- `class error_code`
- `namespace std`
- `errorFunc`

## Control Flow
- The `RUN:` prologue invokes `bugprone-unused-return-value` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 4 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; negative cases assert that nearby constructs stay quiet.

## Dependencies
- test runner command(s): `%check_clang_tidy %s bugprone-unused-return-value %t -- \`
- test runner command(s): `-config='{CheckOptions: {bugprone-unused-return-value.CheckedFunctions: "^::std::remove$;^::std::remove_if$;^::std::unique$", bugprone-unused-return-value.CheckedReturnTypes: "", bugprone-unused-return-value.AllowCastToVoid: true}}'`
- test runner command(s): `%check_clang_tidy -check-suffixes=NOCAST %s bugprone-unused-return-value %t -- \`

## Integration Points
- The direct integration point is the `bugprone-unused-return-value` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unused-return-value-remove.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-unused-return-value.CheckedFunctions`, `bugprone-unused-return-value.CheckedReturnTypes`, `bugprone-unused-return-value.AllowCastToVoid`.

## Risks
- Changes to `bugprone-unused-return-value` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Template instantiation and dependent types make this test sensitive to delayed parsing and language mode changes.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 4 `RUN:` line(s) define how lit executes the test.
- 10 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
