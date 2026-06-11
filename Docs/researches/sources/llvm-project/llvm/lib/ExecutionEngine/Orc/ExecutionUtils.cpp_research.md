# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ExecutionUtils.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ExecutionUtils.cpp`
This file is a broad utility layer: it parses IR ctor/dtor globals, provides local C++ runtime overrides, implements local dynamic/static library definition generators, and synthesizes Windows `__imp_`/PLT-style import stubs for JITLink. Important symbols are `CtorDtorIterator`, `CtorDtorRunner`, `LocalCXXRuntimeOverrides`, `ItaniumCXAAtExitSupport`, `DynamicLibrarySearchGenerator`, `StaticLibraryDefinitionGenerator`, and `DLLImportDefinitionGenerator`; dependencies span LLVM IR inspection, object/archive loading, Mach-O universal binary slicing, and x86_64 JITLink stub builders. Integration-wise this is shared glue used across ORC layers; study notes are that archive materialization only participates in `LookupKind::Static`, DLL import stub generation is x86_64-specific here, and archive/member symbol bookkeeping is carefully destructive to avoid repeat loads.
