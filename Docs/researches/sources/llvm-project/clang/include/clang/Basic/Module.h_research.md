# Research: sources/llvm-project/clang/include/clang/Basic/Module.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Module.h`
- Core data model for Clang modules, C++20 module units/fragments, and serialized PCM identity.
- Important symbols:
  - `ExternalSubmoduleSource` for lazy deserialization.
  - `ModuleFileKey` and `ModuleFileName` distinguish explicit, implicit, and in-memory module file identity/deduplication.
  - `ASTFileSignature` is a fixed 20-byte module-content hash wrapper.
  - `ModuleAttributes`, `ModuleRef`, `ModuleConstructorTag`.
  - `Module::ModuleKind` covers module-map modules, header units, interface/implementation units, partitions, and global/private fragments.
  - Rich state: submodules, headers, unresolved headers/exports/conflicts, imports, exports, direct uses, link libraries, config macros, visibility cache, top headers, AST file association.
  - `VisibleModuleSet` tracks import visibility and conflict callbacks with a generation counter.
- Dependencies/configuration:
  - Depends on filesystem abstractions (`FileEntryRef`, `DirectoryEntryRef`, `FileManager`), source locations, LLVM containers, and `LangOptions`/`TargetInfo` for availability checks.
  - Provides `DenseMapInfo<ModuleFileKey>` specialization for hashed storage.
- Integration role:
  - Central object shared by module map parsing, module loading, visibility checking, serialization, and C++20 module bookkeeping.
  - Distinguishes module-map semantics from named-module semantics in one type.
- Risks:
  - Large mutable state surface with caches (`VisibleModulesCache`) and unresolved/materialized dual references (`ModuleRef`).
  - Top-level AST file identity is stored only on the top-level module; callers must respect that invariant.
  - Many behaviors depend on subtle flags like `IsUnimportable`, `NoUndeclaredIncludes`, `ConfigMacrosExhaustive`, `NamedModuleHasInit`.
- Study notes:
  - Start with `ModuleKind`, `ModuleRef`, header storage, and visibility APIs; those explain most later behavior.
  - `ModuleFileName`’s “kind or suffix length” encoding is compact but easy to misread.
