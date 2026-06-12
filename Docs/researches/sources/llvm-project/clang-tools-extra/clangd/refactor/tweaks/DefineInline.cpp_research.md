# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/DefineInline.cpp

## Purpose
Implements the `DefineInline` tweak that moves an out-of-line function definition body into an existing declaration.

## Important APIs/data structures
- `class DefineInline : public Tweak` stores source definition and target declaration.
- Helpers include `getSemicolonForDecl`, `getSelectedFunction`, `checkDeclsAreVisible`, `qualifyAllDecls`, `renameParameters`, `findTarget`, `getBeginLoc`, and `addInlineIfInHeader`.
- Uses `tooling::Replacements` and `Tweak::Effect::fileEdit` for one- or two-file edits.

## Control flow
`prepare` selects a function definition or complete body, rejects templated-class methods and macro body boundaries, finds an earlier target declaration, and verifies nonlocal references in the body are visible from the declaration location. `apply` finds the target semicolon, optionally inserts `inline`, renames target declaration parameters to match the definition, qualifies body references for the target context, replaces the declaration semicolon with the body, deletes the original definition range, and merges edits when both locations are in the same file.

## Dependencies
Depends on clangd AST/reference/source/tweak utilities, Clang declaration/statement/template APIs, lexer token search, Sema lookup qualification helpers, source manager, and tooling replacements.

## Integration points
Registered as a refactor tweak. It complements `DefineOutline.cpp` by moving code in the opposite direction. It relies on `findExplicitReferences`, `getQualification`, and clangd edit conversion helpers.

## Risks
Function text movement is source-range sensitive and rejects macro body boundaries. Visibility analysis only allows same-file declarations unless class-member ordering makes them visible. Parameter renaming across macros can fail. Qualifying all declarations is best-effort and assumes referenced targets share contexts.

## Test/build signals
Tests should cover free functions, methods, templates/specializations, header inline insertion, parameter-name mismatches, same-file and cross-file moves, invisible referenced declarations, macro parameter references, and deletion range correctness.
