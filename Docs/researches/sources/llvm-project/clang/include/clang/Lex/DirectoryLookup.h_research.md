# Research: sources/llvm-project/clang/include/clang/Lex/DirectoryLookup.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/DirectoryLookup.h`
- Purpose: models one include-search entry in header lookup order, covering normal directories, frameworks, and Apple header maps.
- Key symbols: `DirectoryLookup::LookupType_t`, discriminated union `DLU` (`DirectoryEntryRef` or `HeaderMap*`), bitfields for `DirCharacteristic`, `LookupType`, and `SearchedAllModuleMaps`.
- Core API: `LookupFile(...)` is the main resolver for one search entry, with outputs for search path, relative path, framework state, suggested module ownership, headermap remapping, and file opening behavior; `DoFrameworkLookup` is the framework-specific helper.
- Dependencies/integration: tightly coupled to `HeaderSearch`, `ModuleMap`, `HeaderMap`, `FileManager`, `SourceManager`, and module-awareness during include resolution.
- Risks/study notes: API has many out-parameters and mode flags, so call-site correctness matters; the union is manually discriminated by `LookupType`, making misuse of `getDir`/`getHeaderMap` a structural hazard if invariants break.
