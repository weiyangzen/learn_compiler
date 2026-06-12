# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unused-local-non-trivial-variable.cpp

## Purpose
This file exercises detection of unused local variables whose construction/destruction is non-trivial and therefore suspicious. It is a narrowly scoped clang-tidy regression input for `bugprone-unused-local-non-trivial-variable`, not production library code.

## Important APIs/Data Structures
- `class Ptr`
- `class Future`
- `class FooBar`
- `class FooQux`
- `class FizzFoo`
- `struct Units`
- `struct Holder`
- `namespace async`
- `namespace a`

## Control Flow
- The `RUN:` prologue invokes `bugprone-unused-local-non-trivial-variable` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 3 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c++17-or-later %s bugprone-unused-local-non-trivial-variable %t -- \`
- test runner command(s): `-config="{CheckOptions: {bugprone-unused-local-non-trivial-variable.IncludeTypes: '::async::Future;::async::Foo.*', bugprone-unused-local-non-trivial-variable.ExcludeTypes: '::async::FooBar'}}" \`
- test runner command(s): `-- -fexceptions`

## Integration Points
- The direct integration point is the `bugprone-unused-local-non-trivial-variable` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unused-local-non-trivial-variable.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-unused-local-non-trivial-variable.IncludeTypes`, `bugprone-unused-local-non-trivial-variable.ExcludeTypes`, `c++17-or-later`.

## Risks
- Changes to `bugprone-unused-local-non-trivial-variable` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Template instantiation and dependent types make this test sensitive to delayed parsing and language mode changes.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 3 `RUN:` line(s) define how lit executes the test.
- 6 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
