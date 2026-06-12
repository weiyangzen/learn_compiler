# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-reference-coroutine-parameters.cpp

## Purpose
This file exercises detection of coroutine parameters passed by reference. It is a narrowly scoped clang-tidy regression input for `cppcoreguidelines-avoid-reference-coroutine-parameters`, not production library code.

## Important APIs/Data Structures
- `struct coroutine_traits`
- `struct coroutine_handle`
- `struct Awaiter`
- `struct Coro`
- `struct promise_type`
- `struct Obj`
- `namespace std`
- `from_address`

## Control Flow
- The `RUN:` prologue invokes `cppcoreguidelines-avoid-reference-coroutine-parameters` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 16 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c++20-or-later %s cppcoreguidelines-avoid-reference-coroutine-parameters %t`

## Integration Points
- The direct integration point is the `cppcoreguidelines-avoid-reference-coroutine-parameters` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-reference-coroutine-parameters.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `c++20-or-later`.

## Risks
- Changes to `cppcoreguidelines-avoid-reference-coroutine-parameters` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Template instantiation and dependent types make this test sensitive to delayed parsing and language mode changes.
- Coroutine recognition depends on the selected C++ standard and the minimal coroutine support declarations.

## Test/Build Signals
- 1 `RUN:` line(s) define how lit executes the test.
- 7 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
- Local `NOLINT` markers suppress unrelated diagnostics so the target check remains isolated.
