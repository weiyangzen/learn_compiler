# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/inconsistent-ifelse-braces-consteval-if.cpp

## Purpose
This C++23 test verifies `readability-inconsistent-ifelse-braces` inside `if consteval` and its optional `else` block. It ensures normal nested `if` statements are still checked in immediate-function contexts.

## Important APIs/Data Structures
The file defines `cond`, `do_something`, positive function `f`, and negative function `g`. The fixtures are nested ordinary `if` statements inside `if consteval` and `else` blocks.

## Control Flow
`f` contains inconsistent nested branches that should receive braces both inside the `if consteval` block and inside the `else` block. `g` contains fully braced nested branches in the consteval arm and fully unbraced nested branches in the else arm, which should not warn.

## Dependencies
The test depends on `%check_clang_tidy` and C++23-or-later mode for `if consteval`.

## Integration Points
It integrates the braces checker with the AST representation and source ranges for C++23 consteval-if statements.

## Risks
The checker must not treat the `if consteval` construct itself as an ordinary conditional needing paired branch analysis. It should inspect nested ordinary if/else statements without corrupting consteval syntax.

## Test/Build Signals
Expected diagnostics and `CHECK-FIXES` lines verify brace insertion only for inconsistent nested statements.
