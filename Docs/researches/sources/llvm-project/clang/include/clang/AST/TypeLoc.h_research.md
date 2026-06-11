# Research: sources/llvm-project/clang/include/clang/AST/TypeLoc.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeLoc.h`
Purpose: defines `clang::TypeLoc`, the source-location sidecar for `QualType`, plus the full family of concrete `*TypeLoc` wrappers used to preserve spelling/source structure of types independently from canonical `Type` nodes.

Important symbols/configuration:
- `TypeLoc` stores `Ty` as an opaque `QualType` pointer and `Data` as an untyped tail-allocated blob; `getTypeLocClass()` mirrors `Type::TypeClass` plus `Qualified`.
- `UnqualTypeLoc` and `QualifiedTypeLoc` split qualified vs unqualified storage; `QualifiedTypeLoc` intentionally stores no direct qualifier locations.
- `ConcreteTypeLoc` and `InheritingConcreteTypeLoc` are the metaprogramming backbone. They compute local-data size/alignment, inner-type layout, and pointer arithmetic for tail storage.
- Concrete loc classes encode spelling for most type forms: `BuiltinTypeLoc`, `TagTypeLoc`, `FunctionTypeLoc`, `TemplateSpecializationTypeLoc`, `AutoTypeLoc`, `ObjCObjectTypeLoc`, `AtomicTypeLoc`, etc.
- `TypeLoc::getAsAdjusted()` peels syntactic wrappers such as parens, attributes, macro qualification, and adjusted types.

Dependencies/integration:
- Depends on `TypeBase.h`, `TemplateBase.h`, `NestedNameSpecifierBase.h`, `Specifiers.h`, `SourceLocation.h`, and LLVM alignment/casting helpers.
- Integrates with `TypeSourceInfo` via tail-allocated storage immediately after the `TypeSourceInfo` object.
- Macro-generated type families depend on `TypeLocNodes.def` and `TypeNodes.inc`.

Risks:
- Heavy reliance on raw `void *` storage, `memcpy`, `memset`, `reinterpret_cast`, and alignment math makes this ABI/layout-sensitive.
- Many `copy` paths assume the exact same full-data size and type identity.
- Several comments note intentionally missing source fidelity or incomplete implementations (`FIXME` for vectors, qualifiers, decltype parens, etc.), so tooling must not assume complete spelling reconstruction.

Study notes:
- Read this as a memory-layout framework first, then as a catalog of concrete loc records.
- Track the “inner type” contract: many locs are wrappers whose next `TypeLoc` lives immediately after their local tail data.
