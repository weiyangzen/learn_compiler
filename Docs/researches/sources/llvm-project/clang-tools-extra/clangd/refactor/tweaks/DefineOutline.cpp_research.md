# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/DefineOutline.cpp

## Purpose
Implements the `DefineOutline` tweak that moves an inline function body out of a declaration or creates an out-of-line body for a declaration.

## Important APIs/data structures
- `class DefineOutline : public Tweak` stores source function and `SameFile` decision.
- Helpers include `getSourceFile`, `findContextForNS`, `getFunctionSourceAfterReplacements`, `deleteTokensWithKind`, `getFunctionSourceCode`, `getDeletionRange`, and insertion-anchor logic.
- `InsertionPoint`, `InsertionAnchor`, and `RelativeInsertPos` model placement in implementation files.

## Control flow
`prepare` selects a function, rejects deleted/out-of-line definitions and existing definitions, rejects unsupported templates/specializations, determines whether same-file outlining is required, and filters unnamed contexts. `apply` finds an adjacent definition anchor through the index or a corresponding source file/fallback insertion point, reads the target file via VFS, computes namespace context, renders a cleaned/qualified function definition, inserts it, replaces the original body/defaulted marker with `;`, removes `inline` when needed, and merges edits for same-file moves.

## Dependencies
Depends on clangd header/source switching, symbol lookup/index location conversion, namespace insertion helpers, AST/reference/source/tweak utilities, token buffers, Clang declaration/template/attribute APIs, and tooling replacements.

## Integration points
Registered as a code action and paired conceptually with `DefineInline`. It integrates with the symbol index to find adjacent definitions and with the filesystem to read implementation files. It also uses external namespace-placement helpers such as `getEligiblePoints` and `getNamespaceAtPosition`.

## Risks
Placement is heuristic when only indexed definition locations are available. Token deletion for `inline`, `virtual`, `static`, `explicit`, `override`, and `final` can fail with macro spellings. Generated source must handle templates, default arguments, constructors, destructors, and defaulted functions correctly. It does not create missing implementation files.

## Test/build signals
Tests should cover same-file class-template constraints, source/header switching, adjacent-definition anchoring, namespace placement, default arguments removal, specifier/attribute cleanup, constructors with initializer lists, `= default`, cross-file edit creation, and errors when target files cannot be read.
