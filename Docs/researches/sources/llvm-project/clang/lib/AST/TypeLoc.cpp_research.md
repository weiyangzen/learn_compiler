# Research: sources/llvm-project/clang/lib/AST/TypeLoc.cpp

Source group: `group-004840-9bdd05b256a5`
Grouped report: `Docs/researches/groups/group-004840-9bdd05b256a5_research.md`

## `sources/llvm-project/clang/lib/AST/TypeLoc.cpp`
Purpose: implementation of `TypeLoc`, Clang’s source-location wrapper for semantic `Type` trees. It manages per-node source-data sizing/alignment, traversal to child `TypeLoc`s, initialization of trivial source info, copying, and source-range queries for diagnostics/refactoring.

Important symbols/configuration:
- Visitor utilities: `TypeLocRanger`, `TypeAligner`, `TypeSizer`, `NextLoc`, `TypeLocCopier`, `TSTChecker`, `GetContainedAutoTypeLocVisitor`.
- `TypeLoc::getFullDataSizeForType`, `getLocalAlignmentForType`, `getNextTypeLocImpl`, `initializeImpl`, `copy`: these define the packed memory layout of `TypeSourceInfo`.
- Range logic in `getBeginLoc`, `getEndLoc`, `getNonElaboratedBeginLoc`, `findNullabilityLoc`, `findExplicitQualifierLoc`, `getPrefix`, `IgnoreParensImpl`; these are syntax-sensitive and distinguish prefix vs suffix declarator forms.
- Specialized initializers for `ObjC*TypeLoc`, `TemplateSpecializationTypeLoc`, `AutoTypeLoc`, `DeducedTemplateSpecializationTypeLoc`, `TypeOfTypeLoc`, `UnaryTransformTypeLoc`, plus trivial concept-reference construction for constrained `auto`.
- `BuiltinTypeLoc::getWrittenTypeSpec` maps semantic builtin kinds back to parsed type-specifier tokens, using extra local data when the written spelling is ambiguous.

Dependencies:
- Depends on `TypeLoc` subclasses, `ASTContext` trivial `TypeSourceInfo` creation, template argument location infrastructure, `NestedNameSpecifierLocBuilder`, concepts (`ConceptReference`), source ranges/locations, and attribute objects for nullability and other annotated types.
- Generated `TypeLocNodes.def` drives most exhaustive per-subclass visitor dispatch.

Integration role:
- Bridges parser-produced spelling info and AST semantic types. Diagnostics, fix-its, refactoring, pretty-printing, and any tool needing exact written syntax rely on these location trees rather than raw `Type`.
- The layout/alignment code is effectively binary-tooling relevant inside Clang’s AST arena: `TypeSourceInfo` consumers assume packed per-node data is computed identically here and in allocation sites.

Risks:
- Memory-layout code is fragile: incorrect alignment/size logic or `copy()` assumptions can corrupt adjacent `TypeLoc` payloads.
- Source-range computation is syntax-form dependent; mistakes here yield misleading diagnostics for trailing returns, array/function declarators, elaborated names, or ObjC pointer sugar.
- Trivial initialization intentionally reuses one `SourceLocation`; downstream code must not mistake these synthesized `TypeLoc`s for precise parser output.

Study notes:
- Start with the generic infrastructure (`getFullDataSizeForType`, `initializeImpl`, `copy`) before the per-type initializers.
- `TypeLoc` traversal mirrors `Type` structure but tracks written syntax, so “next” means inner declarator/type component, not arbitrary AST child order.
- The file’s main invariants are: each `TypeLoc` knows its local payload size/alignment, can expose the next inner `TypeLoc`, and can reconstruct enough spelling info for diagnostics even from trivial source info.
