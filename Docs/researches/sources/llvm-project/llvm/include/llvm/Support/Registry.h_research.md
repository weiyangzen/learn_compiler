# Research: sources/llvm-project/llvm/include/llvm/Support/Registry.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Registry.h`
- Purpose: linker- and static-constructor-based plugin registry framework for discovering implementations without manual central registration.
- Key symbols: `SimpleRegistryEntry`, template `Registry<T, ...>`, nested `node`, `iterator`, `Add<V>`, storage helpers in `detail`, and macros `LLVM_DECLARE_REGISTRY`, `LLVM_DEFINE_REGISTRY`, `LLVM_INSTANTIATE_REGISTRY`.
- Dependencies/integration/risk: depends on `DynamicLibrary`, iterator helpers, and ABI/export macros; Windows DLL concerns heavily shape the design. Risks: correct declaration/definition macro pairing is mandatory, global registration order is constructor-driven, and ctor-parameterized registries cannot use the old instantiate macro.
