# Research: sources/llvm-project/clang/include/clang/Lex/ModuleLoader.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/ModuleLoader.h`
- Purpose: abstract interface for loading named modules and global module indexes, with a small result wrapper describing non-success variants.
- Key symbols: `ModuleIdPath`, `ModuleLoadResult` (`Normal`, `MissingExpected`, `ConfigMismatch`), `ModuleLoader` virtual API, and `TrivialModuleLoader` no-op implementation.
- Core API: `loadModule`, `createModuleFromSource`, `makeModuleVisible`, `loadGlobalModuleIndex`, `lookupMissingImports`, plus helper `getFlatNameFromPath`.
- Dependencies/integration: bridges lexer/preprocessor import handling with actual module build/load machinery; depends on `clang::Module`, identifier paths, and source locations.
- Risks/study notes: `ModuleLoadResult` distinguishes failure classes without exceptions, so callers need to inspect both pointer and kind; `HadFatalFailure` is mutable shared state that likely influences later recovery behavior.
