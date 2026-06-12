# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/use-after-move.cpp

## Purpose
This file exercises flow-sensitive tracking of moved-from objects, reinitialization operations, and later uses. It is a narrowly scoped clang-tidy regression input for `bugprone-use-after-move`, not production library code.

## Important APIs/Data Structures
- `struct optional`
- `struct any`
- `class A`
- `class T`
- `class AnnotatedContainer`
- `struct B`
- `struct unique_ptr`
- `class Container`
- `struct S`
- `struct Convertible`

## Control Flow
- The `RUN:` prologue invokes `bugprone-use-after-move` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 94 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include primary warnings and explanatory notes checked with `CHECK-NOTES`.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c++11,c++14 -check-suffixes=,CXX11 %s bugprone-use-after-move %t -- \`
- test runner command(s): `-config='{CheckOptions: { \`
- test runner command(s): `bugprone-use-after-move.InvalidationFunctions: "::Database<>::StaticCloseConnection;Database<>::CloseConnection;FriendCloseConnection;FreeCloseConnection", \`
- included header <deque>
- included header <forward_list>
- included header <list>
- included header <map>
- included header <set>
- included header <string>
- included header <unordered_map>

## Integration Points
- The direct integration point is the `bugprone-use-after-move` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/use-after-move.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-use-after-move.InvalidationFunctions`, `bugprone-use-after-move.ReinitializationFunctions`, `c++11`, `c++17-or-later`.

## Risks
- Changes to `bugprone-use-after-move` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Template instantiation and dependent types make this test sensitive to delayed parsing and language mode changes.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 12 `RUN:` line(s) define how lit executes the test.
- 180 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
