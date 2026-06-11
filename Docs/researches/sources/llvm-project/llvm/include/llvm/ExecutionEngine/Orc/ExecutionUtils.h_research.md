# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutionUtils.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutionUtils.h`
- Purpose: mixed utility header for ctor/dtor discovery/execution, local C++ runtime overrides, dynamic/static library definition generators, and COFF dllimport stub generation.
- Important symbols: `CtorDtorIterator`, `StaticInitGVIterator`, `CtorDtorRunner`, `LocalCXXRuntimeOverrides{Base}`, `ItaniumCXAAtExitSupport`, `DynamicLibrarySearchGenerator`, `StaticLibraryDefinitionGenerator`, `DLLImportDefinitionGenerator`.
- Dependencies / integration: touches IR (`Module`, globals), archive/object loading, `ObjectLayer`, `ExecutionSession`, `JITDylib`, host `DynamicLibrary`, and JITLink graph generation. These are helper building blocks commonly used by `LLJIT` platform/process-symbol setup.
- Risks / study notes: this file mixes hosted-only features with generic ones; callers need to distinguish in-process assumptions (`LocalCXXRuntimeOverridesBase`). Static-library and DLL-import generators are delayed materialization mechanisms, so lookup order and symbol filtering materially affect behavior.
