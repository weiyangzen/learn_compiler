# Research: sources/llvm-project/clang/lib/Basic/Module.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/Module.cpp`
- Purpose: implements Clang module metadata, availability checks, feature requirements, export/import visibility, umbrella/header bookkeeping, and textual printing/dumping. Key symbols: `Module::isUnimportable`, `isAvailable`, `directlyUses`, `addRequirement`, `markUnavailable`, `getExportedModules`, `buildVisibleModulesCache`, `VisibleModuleSet::setVisible`.
- Dependencies/integration: ties together `LangOptions`, `TargetInfo`, `FileManager`, module maps, and import visibility; it is the semantic model behind Clang modules and named-module fragments. Risks/study notes: availability is propagated down the submodule tree, wildcard exports/import visibility rules are nontrivial, `_Builtin_stddef`/`ptrauth` usage is specially exempted, and module printing includes partially resolved state from headers/exports/conflicts.
