# Research: sources/llvm-project/clang/lib/Lex/HeaderSearch.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Lex/HeaderSearch.cpp`
- Purpose: central include-resolution engine for Clang. It manages search paths, headermaps, frameworks, module-map discovery/loading, include-once behavior, diagnostics, and include-path suggestion logic.
- Important symbols/configuration: `HeaderSearch` and `DirectoryLookup` dominate; key flows are `LookupFile`, `DoFrameworkLookup`, `LookupSubframeworkHeader`, `ShouldEnterIncludeFile`, module-map parse/load helpers, and module-cache filename generation. Statistics like `NumIncluded` and `NumFrameworkLookups` instrument behavior.
- Dependencies/integration: integrates `FileManager`, `SourceManager`, `Preprocessor`, `ModuleMap`, VFS, headermaps, and diagnostics. It is the bridge from a textual `#include`/`@import` spelling to concrete files plus optional module suggestions and module-map side effects.
- Risks/study notes: behavior is highly stateful and cache-heavy (`LookupFileCache`, framework cache, directory module-map state, per-file `HeaderFileInfo`); path normalization and symlink handling affect module association; lazy module-map loading materially changes lookup paths and diagnostics; framework/private-header and MSVC-compat branches are important for platform-specific behavior.
