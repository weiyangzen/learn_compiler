# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/UsingInserter.h

## Purpose
`UsingInserter.h` declares a clang-tidy utility for adding local `using` declarations and tracking when qualified names can be shortened.

## Important APIs/data structures
- `UsingInserter` stores a `SourceManager` reference and a set of recorded `(FunctionDecl *, qualified name)` entries.
- `createUsingDeclaration()` returns an optional insertion fix-it.
- `getShortName()` returns either the unqualified suffix or the original qualified name.

## Control flow
Consumers instantiate the helper, request using declarations near matched statements, and use recorded state to decide replacement spelling.

## Dependencies
It depends on Clang declarations, statements, diagnostics, source management, `std::optional`, and `std::set`.

## Integration points
This utility is useful for checks that insert repeated references to a qualified symbol inside a function and prefer a local using declaration over fully qualified replacements.

## Risks
State is scoped to the helper instance and current AST. Callers must tolerate `std::nullopt` when insertion is unsafe or redundant.

## Test/build signals
Compilation validates AST and diagnostic types. Behavior should be tested via clang-tidy fix-it scenarios.
