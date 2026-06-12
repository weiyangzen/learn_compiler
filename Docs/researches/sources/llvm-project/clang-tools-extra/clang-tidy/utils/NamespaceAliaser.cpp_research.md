# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/NamespaceAliaser.cpp

## Purpose
`NamespaceAliaser.cpp` implements function-local namespace alias insertion for clang-tidy fixes that want shorter namespace spellings.

## Important APIs/data structures
- `NamespaceAliaser::createAlias()` attempts to insert `namespace abbr = qualified::namespace;` after a function body's opening brace.
- `getNamespaceName()` returns the chosen alias for a namespace near a statement or the original namespace.
- `AddedAliases` maps each function to namespace-to-abbreviation choices.
- A local matcher detects namespace alias declarations targeting the requested namespace.

## Control flow
The helper finds the surrounding function and rejects statements outside function bodies. It reuses an existing matching alias if found, otherwise tries abbreviations in order and skips candidates that conflict with declarations in the function or ancestors. On success it records the alias and returns an insertion fix-it.

## Dependencies
The implementation depends on local `ASTUtils::getSurroundingFunction`, Clang AST matchers, `Lexer::getLocForEndOfToken`, `SourceManager`, and LLVM strings/maps.

## Integration points
Checks can call `createAlias()` before replacing qualified names and then call `getNamespaceName()` to decide whether to print the alias or full namespace.

## Risks
The code has explicit FIXME notes: existing alias order is not checked, and file/class-scope aliases are not considered. Conflict detection is matcher-based and may be conservative or miss semantic masking cases.

## Test/build signals
Tests should cover inserting into function bodies, reusing existing aliases, abbreviation conflicts, aliases in nested scopes, and no-op behavior outside functions. Build coverage comes from clang-tidy utils.
