# Research: sources/llvm-project/clang/include/clang/AST/TemplateBase.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/TemplateBase.h`
Purpose: core representation for template arguments and their source-location wrappers. This is foundational C++ template AST/storage infrastructure.

Important symbols/configuration:
- `TemplateArgument` stores one of ten `ArgKind`s in a tagged union with compact bitfields and opaque pointers.
- Specialized storage structs:
  - `DA` for declaration args plus parameter type.
  - `I` for integral args, optimized for `<=64` bits and ASTContext-allocated spill for larger values.
  - `V` for `APValue`-backed structural values.
  - `A` for packs.
  - `TA` for template/template-expansion names plus optional expansion count.
  - `TV` for type or expression payloads plus defaulted/canonical flags.
- Key APIs: `getDependence`, `isDependent`, `isPackExpansion`, `getAsType`, `getAsDecl`, `getAsIntegral`, `getAsExpr`, `pack_elements`, `structurallyEquals`, `Profile`.
- `TemplateArgumentLocInfo` is a compact tagged wrapper around either `TypeSourceInfo *`, `Expr *`, out-of-line template-name location payload, or trivial `SourceLocation`.
- `TemplateArgumentLoc` pairs semantic `TemplateArgument` with source-form info and asserts kind/location compatibility.
- `TemplateArgumentListInfo` is a transient vector-backed list; `ASTTemplateArgumentListInfo` is the AST-safe trailing-object copy.
- `ASTTemplateKWAndArgsInfo` packages `<...>` and optional `template` keyword location for embedding in AST nodes.

Dependencies:
- Depends on `DependenceFlags`, `TemplateName`, `TypeBase`, `NestedNameSpecifierBase`, `ASTContext`, LLVM APInt/APSInt utilities, `PointerUnion`, and `TrailingObjects`.
- Also provides `llvm::PointerLikeTypeTraits<clang::Expr *>` because this header only has forward decls.

Integration role:
- Central semantic/value representation used across parsing, sema, template instantiation, canonicalization, diagnostics, and AST storage.
- Location wrappers bridge semantic template args to exact source spelling for diagnostics and AST dumping.

Risks:
- Heavy use of tagged unions, opaque pointers, and manual invariants means bugs can become subtle memory/layout issues.
- Pack arguments may reference externally-owned arrays; callers must ensure lifetime unless using `CreatePackCopy`.
- Kind-specific accessors rely on assertions, so misuse is caught only in assert-enabled builds.
- `TemplateArgumentLocInfo` has architecture-sensitive encoding (`EmbedLocInPointer`), which is efficient but nontrivial to reason about.

Study notes:
- Distinguish semantic canonical forms (`TemplateArgument`) from written syntax (`TemplateArgumentLoc`).
- The `IsDefaulted` bit is carried across all representations and matters for diagnostics and deduction behavior.
- The trailing-object variants show the boundary between temporary parser/sema containers and AST-owned persistent storage.
