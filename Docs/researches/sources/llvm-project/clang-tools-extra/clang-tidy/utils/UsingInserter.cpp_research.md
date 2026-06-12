# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/UsingInserter.cpp

## Purpose
`UsingInserter.cpp` implements a helper that inserts function-local `using` declarations and then lets checks use shorter names safely.

## Important APIs/data structures
- `createUsingDeclaration()` attempts to insert `using qualified::name;` after the surrounding function body's opening brace.
- `getShortName()` returns the unqualified name only if a corresponding using declaration has been recorded.
- `AddedUsing` tracks `(FunctionDecl *, qualified name)` pairs.
- `getUnqualifiedName()` extracts the suffix after the final `::`.

## Control flow
The helper finds the surrounding function, rejects duplicate requested using declarations, computes the insertion location, and restricts insertion to the main file. It then detects existing using declarations, local declaration conflicts, and references to conflicting declarations before returning an insertion fix-it.

## Dependencies
The implementation depends on local `ASTUtils::getSurroundingFunction`, Clang AST matchers, `Lexer::getLocForEndOfToken`, `SourceManager`, and fix-it diagnostics.

## Integration points
Checks can call `createUsingDeclaration()` when they want to replace a fully qualified name with a shorter spelling, then call `getShortName()` when forming replacement text.

## Risks
The implementation notes that masking is not fully solved without semantic analysis. It avoids headers by requiring the insertion location to be in the main file. Function bodies are assumed to exist for insertion.

## Test/build signals
Tests should cover insertion, duplicate suppression, existing using declarations, conflicts with declarations and references, main-file restriction, and `getShortName()` behavior.
