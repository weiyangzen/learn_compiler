# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/AddUsing.cpp

## Purpose
Implements the `AddUsing` tweak that removes a namespace qualifier from a selected qualified reference/type and inserts an equivalent `using` declaration in an appropriate scope.

## Important APIs/data structures
- `class AddUsing : public Tweak` stores the qualifier, spelling, name, and must-insert-after location.
- `UsingFinder` walks the AST to find relevant existing `UsingDecl`s.
- `InsertionPointData` describes insertion location, suffix spacing, and full-qualification style.
- Helpers include `findInsertionPoint`, `isNamespaceForbidden`, and `getNNSLAsString`.

## Control flow
`prepare` rejects headers, finds a selected `DeclRefExpr` or relevant `TypeLoc`, verifies the qualifier is a namespace qualifier, respects configured fully-qualified namespace bans, rejects macro-body qualifier spellings, maps expanded tokens back to spelled text, and records the spelled qualifier/name. `apply` removes the spelled qualifier, finds or skips a `using` insertion if already present, emits a `using` declaration with local qualification style, and returns main-file replacements.

## Dependencies
Depends on clangd AST/source/config/tweak utilities, Clang AST nodes for expressions/types/nested-name-specifiers, recursive AST visitor, syntax token buffers, source manager, and tooling replacements.

## Integration points
Registered as a refactor code action through `REGISTER_TWEAK`. Uses `Config::current().Style.FullyQualifiedNamespaces`, selection-tree context, token-buffer spelling mapping, and `Effect::mainFileEdit`.

## Risks
Insertion-point selection is heuristic and can be awkward around comments or namespace braces. It intentionally only handles namespace-only qualifiers, not qualifiers containing record types. It refuses headers and macro-body expansions, limiting availability but avoiding surprising edits.

## Test/build signals
Tests should cover decl refs, tag/typedef/template type locs, existing using detection, namespace-local insertion, top-level fallback, forbidden namespaces, macros, headers, and style preservation for leading `::`. Build signal is registration into `clangDaemonTweaks`.
