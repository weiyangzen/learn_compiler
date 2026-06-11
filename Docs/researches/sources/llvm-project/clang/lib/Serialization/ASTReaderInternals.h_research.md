# Research: sources/llvm-project/clang/lib/Serialization/ASTReaderInternals.h

Source group: `group-004986-1a702a41959f`
Grouped report: `Docs/researches/groups/group-004986-1a702a41959f_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTReaderInternals.h`

- Purpose: internal type/trait declarations for the AST reader’s on-disk lookup tables. This header defines how serialized names, identifiers, selectors, headers, and specialization tables are keyed, hashed, merged, and decoded.
- Important symbols:
  - `ASTDeclContextNameLookupTraitBase` plus `ASTDeclContextNameLookupTrait`: general decl-context name lookup from on-disk tables keyed by `DeclarationName`.
  - `ModuleLocalNameLookupTrait`: variant keyed by `(DeclarationName, Module)` for module-local visible lookup.
  - `LazySpecializationInfoLookupTrait`: lookup of lazily-loaded specializations keyed by `unsigned`.
  - `ASTIdentifierLookupTraitBase` / `ASTIdentifierLookupTrait`: identifier-table lookup, including reuse of a pre-existing `IdentifierInfo` and dependency-aware macro metadata.
  - `ASTSelectorLookupTrait`: Objective-C global method pool lookup keyed by `Selector`.
  - `HeaderFileInfoTrait`: header-search metadata lookup keyed by file identity information (`size`, `mtime`, filename, imported bit).
  - Table aliases/wrappers: `DeclContextLookupTable`, `ModuleLocalLookupTable`, `LazySpecializationInfoLookupTable`, `ASTIdentifierLookupTable`, `ASTSelectorLookupTable`, `HeaderFileInfoLookupTable`.
- Design details worth noting:
  - Several traits define `data_type_builder` with deduplication that starts as linear scan and upgrades to `DenseSet` after a small threshold; this is a performance/memory tradeoff for typical small result sets.
  - `MaxTables = 4` on multiple traits suggests the reader may condense or cap layered lookup sources after a small number of tables.
  - Key decoding is split into `ReadKeyDataLength`, `ReadKey`, `ReadDataInto`/`ReadData`, and `ReadFileRef`, matching LLVM on-disk hash table conventions.
- Dependencies visible here:
  - `MultiOnDiskHashTable`, LLVM on-disk chained hash tables, `DenseSet`, `SmallVector`, `StringRef`.
  - Clang serialization IDs (`GlobalDeclID`, `IdentifierID`, `SelectorID`), `DeclarationName`, `Module`, header-search structures, Objective-C method decls.
- Integration role: this header provides the lookup-layer contract used by `ASTReader` to answer “what decls/identifiers/selectors/header metadata exist in this module file?” without eagerly deserializing everything. It is foundational for lazy name lookup and module import performance.
- Risks / sharp edges:
  - Trait code is serialization-format sensitive; key/data readers must stay byte-for-byte aligned with writers.
  - Equality/hash behavior must match canonical AST identity rules, especially for `DeclarationName`, selector keys, and module-local lookup keys.
  - Header lookup uses file metadata and path identity, so stale mtimes / path normalization / symlink differences are likely correctness-sensitive areas.
- Study notes:
  - Treat this header as the “schema” for on-disk reader-side lookup behavior, not business logic.
  - When debugging lazy lookup bugs, start with the relevant trait’s key type, `ComputeHash`, `ReadKey`, and dedup/merge path before looking at higher-level ASTReader callers.
