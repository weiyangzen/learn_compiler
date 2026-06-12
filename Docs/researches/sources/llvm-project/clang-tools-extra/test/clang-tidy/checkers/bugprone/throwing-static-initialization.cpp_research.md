# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/throwing-static-initialization.cpp

## Purpose
This file exercises detection of static or thread-local initialization paths that can throw before ordinary exception handling can catch them. It is a narrowly scoped clang-tidy regression input for `bugprone-throwing-static-initialization`, not production library code.

## Important APIs/Data Structures
- `struct S`
- `struct T`
- `struct U`
- `struct V`
- `struct Cleanup`
- `struct W`
- `struct X`
- `struct Y`
- `struct Z`
- `struct UserConv_Bad`

## Control Flow
- The `RUN:` prologue invokes `bugprone-throwing-static-initialization` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through 6 local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include raw clang-tidy output checked with `FileCheck` prefixes; negative cases assert that nearby constructs stay quiet; preprocessor-controlled branches exercise configuration or language-version differences.

## Dependencies
- test runner command(s): `clang-tidy %s -checks="-*,bugprone-throwing-static-initialization" -- -std=c++17 -target x86_64-pc-linux-gnu \`
- test runner command(s): `| FileCheck %s -check-prefix=CHECK-EXCEPTIONS \`
- test runner command(s): `-implicit-check-not="{{warning|error}}:"`

## Integration Points
- The direct integration point is the `bugprone-throwing-static-initialization` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/throwing-static-initialization.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `NONEXCEPTIONS`, `c++17`.

## Risks
- Changes to `bugprone-throwing-static-initialization` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.

## Test/Build Signals
- 6 `RUN:` line(s) define how lit executes the test.
- 55 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
