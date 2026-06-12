# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/SwapIfBranches.cpp

## Purpose

Implements a hidden refactor that swaps the `then` and `else` branches of an `if` statement.

## Important APIs and Data Structures

`SwapIfBranches`, selected `IfStmt`, `toHalfOpenFileRange()`, `toSourceCode()`, and two branch replacements are the important pieces.

## Control Flow

`prepare()` accepts an `IfStmt` with both branches. `apply()` computes half-open ranges for the branches, reads their source text, and replaces each branch range with the other branch's code.

## Dependencies

Depends on clang AST statements, clangd source-code utilities, parsed AST, logger, and tooling replacements.

## Integration Points

Registered as a hidden tweak, likely used by tests or as a building block rather than a broadly advertised action.

## Risks

Branch source ranges must be valid file ranges; macros, dangling-else formatting, comments, and missing braces can produce surprising text movement.

## Test and Build Signals

Signals are tweak tests for braced and unbraced branches, invalid range rejection, macro handling, and syntactically valid swapped output.
