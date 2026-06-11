# Research: sources/llvm-project/clang/include/clang/ExtractAPI/API.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/API.h`
Purpose: core data model for ExtractAPI. It defines the record hierarchy used to represent symbols, parent/child relationships, templates, comments, and the owning `APISet`.

Important symbols/configuration:
- `Template` captures template parameter metadata; current constructors only collect `TemplateTypeParmDecl`-style parameters and skip null/non-type/template-template params visible through the generic list.
- `SymbolReference` is the lightweight cross-symbol link (`Name`, `USR`, `Source`, optional `Record`).
- `APIRecord` is the abstract base with `RecordKind`, identifier fields, location/availability/linkage, doc comments, declaration fragments, display kind, and a single-parent `NextInContext` chain.
- `RecordContext` is a manual child-list abstraction for record kinds that can own children.
- Large concrete hierarchy covers namespaces, tags, fields, functions, methods, Objective-C containers/members, macros, typedefs, templates, and specializations.
- `APISet` owns records in a `BumpPtrAllocator`, indexes them by USR, and tracks top-level records.

Dependencies:
- Pulls from Clang AST availability/comments/decls, ExtractAPI declaration fragments, LLVM RTTI/casting, allocator support, and target triple/language metadata.
- Cast support at the bottom integrates `RecordContext` with LLVM `dyn_cast`/`cast` infrastructure.

Integration role:
- This is the central interchange format between AST traversal (`ExtractAPIVisitor`) and serializers (`SymbolGraphSerializer`).
- `APISet::createRecord` both interns records and links them into parent contexts or top-level storage.

Risks:
- Ownership is custom: destructors run through `unique_ptr` deleters while storage comes from `BumpPtrAllocator`; adding new record types requires respecting this pattern.
- `createRecord` returns an existing record if USR already exists, then `dyn_cast<RecordTy>` may yield `nullptr` on type mismatch; callers must assume USR uniqueness by semantic kind.
- `RecordContext` chaining is intrusive and singly linked, so removal/steal correctness matters.
- Template extraction visible here is partial and may omit non-type/template-template parameters unless handled elsewhere.

Study notes:
- Start with `APIRecord`, `RecordContext`, and `APISet::createRecord`; the rest of the file is mostly domain-specific subclasses carrying extra payload.
- `KindForDisplay` is separate from concrete `Kind`, which is important for presenting C++ records as `struct`/`union` even when stored as `CXXClass` variants.
