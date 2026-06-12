# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-capturing-lambda-coroutines.cpp

## Purpose
This file exercises detection of coroutine lambdas whose captures may outlive the lambda closure object. It is a narrowly scoped clang-tidy regression input for `cppcoreguidelines-avoid-capturing-lambda-coroutines`, not production library code.

## Important APIs/Data Structures
- `struct S`

## Control Flow
- The `RUN:` prologue invokes `cppcoreguidelines-avoid-capturing-lambda-coroutines` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 3 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`; preprocessor-controlled branches exercise configuration or language-version differences.

## Dependencies
- test runner command(s): `%check_clang_tidy -std=c++20-or-later %s cppcoreguidelines-avoid-capturing-lambda-coroutines %t -- -- -isystem %S/Inputs/system`
- test runner command(s): `%check_clang_tidy -std=c++23-or-later -check-suffix=,CPP23 %s cppcoreguidelines-avoid-capturing-lambda-coroutines %t \`
- test runner command(s): `-- -config='{CheckOptions: {cppcoreguidelines-avoid-capturing-lambda-coroutines.AllowExplicitObjectParameters: false}}' \`
- included header <coroutines.h>
- local `Inputs` fixtures are part of the clang-tidy test environment
- the coroutine tests intentionally include the local system-style header with `-isystem`

## Integration Points
- The direct integration point is the `cppcoreguidelines-avoid-capturing-lambda-coroutines` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/avoid-capturing-lambda-coroutines.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `cppcoreguidelines-avoid-capturing-lambda-coroutines.AllowExplicitObjectParameters`, `CPP23`, `c++20-or-later`, `c++23-or-later`.

## Risks
- Changes to `cppcoreguidelines-avoid-capturing-lambda-coroutines` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- Coroutine recognition depends on the selected C++ standard and the minimal coroutine support declarations.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 4 `RUN:` line(s) define how lit executes the test.
- 8 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
