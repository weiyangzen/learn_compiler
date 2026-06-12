# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseAutoCheck.cpp

## Purpose
Implements `modernize-use-auto`, replacing redundant explicit type spellings with `auto` for iterators, `new`, explicit casts, and selected template cast functions.

## Important APIs/Data Structures
Uses bound declaration-statement IDs for iterator declarations, `new`, casts, and template casts. Helpers include `getTypeNameLength`, standard iterator/container matchers, `hasWrittenNonListInitializer`, `isSugarFor`, and `replaceExpr`.

## Control Flow
`registerMatchers` installs a combined `DeclStmt` matcher that excludes existing `auto` and dispatches to one of four transformation paths. `replaceIterators` verifies all variables in a declaration initialize from same-type iterator expressions. `replaceExpr` verifies initializer and declaration types match, enforces same canonical type across declarators, checks `MinTypeNameLength`, handles pointer stars based on `RemoveStars`, and emits a replacement for the written type range.

## Dependencies
Depends on AST context, `TypeLoc`, AST matchers, character classification, and `clang::tooling::fixit` source text helpers.

## Integration Points
Registered as `modernize-use-auto`. Options are `MinTypeNameLength` and `RemoveStars`.

## Risks
Multi-declarator declarations, pointers, function pointers, arrays, cv-qualified pointees, and implicit conversions are high-risk and mostly handled by conservative bailouts. Source ranges for complex declarators can include identifiers, requiring special replenishment logic.

## Test/Build Signals
Tests should cover all four matcher paths, type aliases, multi-declarators, pointer star options, minimum length filtering, conversion operators, function pointers, arrays, and already-auto declarations.
