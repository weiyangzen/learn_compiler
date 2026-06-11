# Research: sources/llvm-project/clang/include/clang/Lex/HeaderSearch.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/HeaderSearch.h`
- Purpose: central include resolution and module/header ownership manager for the preprocessor.
- Key state: search paths (`SearchDirs`, `AngledDirIdx`, `SystemDirIdx`), caches (`LookupFileCache`, `FrameworkMap`, header-map index), per-file state (`HeaderFileInfo`), module-map tracking, and external sources for lazy metadata.
- Important types/APIs: `HeaderFileInfo` tracks include/import/pragma-once/module-membership/controlling-macro bits; `LookupFile`, `LookupSubframeworkHeader`, `ShouldEnterIncludeFile`, `findModuleForHeader`, module-map parsing/loading, cached module filename helpers, search-dir iterators/ranges, and include suggestion helpers.
- Dependencies/integration: sits between `Preprocessor`, `Lexer`, `FileManager`, `SourceManager`, `DirectoryLookup`, `HeaderMap`, `ModuleMap`, `HeaderSearchOptions`, and optional external/PCH-backed metadata sources.
- Risks/study notes: this header exposes a very stateful subsystem with many caches and coupled invariants; header inclusion behavior, module ownership, VFS usage tracking, and implicit module discovery all converge here, so implementation order and cache invalidation are likely the main complexity.
