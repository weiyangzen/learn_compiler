# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unhandled-self-assignment-warn-only-if-this-has-suspicious-field.cpp

## Purpose
This file exercises detection of assignment operators for classes with sensitive fields that lack a self-assignment guard or safe copy-and-swap style. It is a narrowly scoped clang-tidy regression input for `bugprone-unhandled-self-assignment`, not production library code.

## Important APIs/Data Structures
- `class PtrField`
- `class TrivialFields`
- `class ClassWithoutFields`

## Control Flow
- The `RUN:` prologue invokes `bugprone-unhandled-self-assignment` through the clang-tidy lit harness and establishes the language mode, target, include path, or check options used by the assertions.
- The body declares just enough C, C++, Objective-C++, or library surface to let clang build the AST nodes that the checker needs.
- Examples then drive the checker through several local declarations or functions, mixing expected-warning cases with intentionally quiet controls.
- Assertion categories in this file include diagnostic text and source locations checked with `CHECK-MESSAGES`.

## Dependencies
- test runner command(s): `%check_clang_tidy %s bugprone-unhandled-self-assignment %t -- \`
- test runner command(s): `-config="{CheckOptions: \`
- test runner command(s): `{bugprone-unhandled-self-assignment.WarnOnlyIfThisHasSuspiciousField: false}}"`

## Integration Points
- The direct integration point is the `bugprone-unhandled-self-assignment` clang-tidy check as selected by the lit `RUN:` line.
- The file integrates with LLVM's `clang-tools-extra/test/clang-tidy` suite through `%check_clang_tidy`, `clang-tidy`, `FileCheck`, and inline `CHECK-*` comments.
- The report path mirrors the source path so this research note can be correlated back to `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/unhandled-self-assignment-warn-only-if-this-has-suspicious-field.cpp` without scanning unrelated project files.
- Options and modes intentionally covered here include `bugprone-unhandled-self-assignment.WarnOnlyIfThisHasSuspiciousField`.

## Risks
- Changes to `bugprone-unhandled-self-assignment` matcher names, diagnostic wording, or note placement will require coordinated updates to this test.
- Because the file uses minimal local declarations, it can drift from real library signatures while still compiling enough for AST matching.
- The configured check options are part of the contract; default-option changes should not be inferred from this file alone.

## Test/Build Signals
- 3 `RUN:` line(s) define how lit executes the test.
- 3 inline `CHECK-*` assertion(s) lock down diagnostics, notes, or fix-it output.
- The source suffix `.cpp` determines whether clang parses it as C, C++, Objective-C++, or a helper header.
