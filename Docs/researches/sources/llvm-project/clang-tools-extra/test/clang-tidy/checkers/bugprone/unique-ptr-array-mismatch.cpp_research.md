# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unique-ptr-array-mismatch.cpp

## Purpose
This file exercises detection of mismatches between `std::unique_ptr<T>` and array allocation or `std::unique_ptr<T[]>` and scalar allocation. It is a narrowly scoped clang-tidy regression input for `bugprone-unique-ptr-array-mismatch`, not production library code.

## Important APIs/Data Structures
- `struct A`
- `struct S`
- `class T`
- `P4`
- `P6`
- `P7`
- `P1`
- `P2`
- `f_ret`
- `CHAR_PTR_VAR`

## Control Flow
- The `RUN:` prologue invokes `bugprone-unique-ptr-array-mismatch` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 9 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; replacement output checked with `CHECK-FIXES`.

## Dependencies
- test runner command(s): `%check_clang_tidy %s bugprone-unique-ptr-array-mismatch %t`
- included header <memory>

## Integration Points
- The direct integration point is the `bugprone-unique-ptr-array-mismatch` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unique-ptr-array-mismatch.cpp` without scanning unrelated project files.

## Risks
- Changes to `bugprone-unique-ptr-array-mismatch` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Fix-it assertions are sensitive to formatting, token spelling, and macro-expansion boundaries.
- Template instantiation and dependent types make this test sensitive to delayed parsing and language mode changes.

## Test/Build Signals
- 1 `RUN:` line(s) define how lit executes the test.
- 25 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
