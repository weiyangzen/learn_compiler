# Research: sources/llvm-project/clang/include/clang/Lex/ModuleMap.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/ModuleMap.h`
- Purpose: declares the in-memory model and loader-facing operations for module maps, associating headers/directories/module declarations with `clang::Module` objects.
- Key types: `ModuleMapCallbacks`, `ModuleHeaderRole`, `KnownHeader`, and extensive internal maps for headers, umbrellas, inferred directories, loaded/parsed module maps, cached module loads, and additional module map files.
- Major APIs: module/header lookup (`findModuleForHeader`, `findAllModulesForHeader`), module creation/inference (`findOrCreateModule`, `inferFrameworkModule`, C++20 module unit/header unit creation), module-map parsing/loading, export/use/conflict resolution, umbrella/header registration, and canonical module-map file identity helpers.
- Dependencies/integration: one of the major coordination points between `HeaderSearch`, `SourceManager`, `DiagnosticsEngine`, `LangOptions`, `TargetInfo`, `ModuleMapFile`, and `clang::Module`.
- Risks/study notes: this subsystem mixes declarative module-map parsing with lazy resolution, shadowing scopes, inferred modules, duplicate header ownership diagnostics, and C++20 modules; correctness depends on many caches staying synchronized with `HeaderSearch`.
