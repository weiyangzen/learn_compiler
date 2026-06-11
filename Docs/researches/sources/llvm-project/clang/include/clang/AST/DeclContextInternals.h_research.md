# Research: sources/llvm-project/clang/include/clang/AST/DeclContextInternals.h

Source group: `group-004767-a5af9e5e6518`
Grouped report: `Docs/researches/groups/group-004767-a5af9e5e6518_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclContextInternals.h`
Internal storage layer for `DeclContext` name lookup tables. It is about representation efficiency and mutation semantics, not language modeling.

Important symbols:
- `StoredDeclsList`: compact container for lookup results under a single `DeclarationName`. Optimized for the common one-declaration case by storing either a `NamedDecl*` directly or a linked `DeclListNode` chain, plus a “has external decls” bit in `PointerIntPair`.
- Key operations:
  - `addOrReplaceDecl`: appends or redeclaration-replaces based on `NamedDecl::declarationReplaces`.
  - `prependDeclNoReplace`: cheap insertion when replacement semantics are not wanted.
  - `remove`, `removeExternalDecls`, `replaceExternalDecls`: maintenance for AST import / module / external source interactions.
  - `erase_if`: central list-rewrite helper that also deallocates `DeclListNode`s through `ASTContext`.
- `StoredDeclsMap`: `SmallDenseMap<DeclarationName, StoredDeclsList, 4>` with a `Previous` back-pointer chain; used as the per-context lookup table.
- `DependentStoredDeclsMap`: extends `StoredDeclsMap` with `FirstDiagnostic`, tying dependent lookup storage to delayed diagnostics.

Dependencies and integration:
- Pulls in `ASTContext`, `Decl*`, `DeclCXX.h`, and `DeclarationName`.
- Uses `ASTContext` memory management for `DeclListNode` allocation/deallocation, so the list representation is arena-managed rather than `new`/`delete`.
- This is the substrate under `DeclContext::lookup`, `buildLookup`, external visible storage completion, and dependent diagnostic handling.

Risks / sharp edges:
- The representation is pointer-tagged and shape-dependent; callers must respect null / single / list forms.
- Replacement semantics depend on `declarationReplaces` and module ownership ordering. Bugs here can surface as duplicate lookup results or incorrect shadowing across modules / AST files.
- `removeExternalDecls` and `replaceExternalDecls` mutate storage while preserving promotion semantics (`VisiblePromoted`); this is subtle module-visibility logic.
- `getASTContext()` assumes list non-emptiness and derives the allocator from an existing decl, so corrupted lists would cascade badly.

Study notes:
- Understand this header as “name-to-chain storage”, not as semantic lookup itself.
- The important invariant is that lookup results remain iteration-friendly while avoiding heap overhead for the common single-decl case.
- Follow with `DeclContext` implementation to see when local lexical lookups are materialized and when external sources are merged in.
