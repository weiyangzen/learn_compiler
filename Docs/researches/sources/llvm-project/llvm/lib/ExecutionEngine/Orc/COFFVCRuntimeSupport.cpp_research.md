# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFVCRuntimeSupport.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFVCRuntimeSupport.cpp`
- Purpose: Locates and loads MSVC/UCRT libraries into a `JITDylib`, and performs extra initialization required for statically linked VC runtimes.
- Important symbols/configuration: `loadStaticVCRuntime` loads `libvcruntime.lib`, `libcmt.lib`, `libcpmt.lib`, and `libucrt.lib`; `loadDynamicVCRuntime` loads `vcruntime.lib`, `msvcrt.lib`, `msvcprt.lib`, and `ucrt.lib`; both append `ntdll.dll` and `Kernel32.dll` to the imported DLL list. `initializeStaticVCRuntime` resolves and runs `__scrt_*` helpers, then aliases `__run_after_c_init` to `__scrt_dllmain_after_initialize_c`.
- Dependencies: Uses `StaticLibraryDefinitionGenerator::Load`, `COFFImportFileScanner`, `lookupAndRecordAddrs`, `ExecutionSession` executor calls, VFS, and MSVC path discovery helpers from `llvm/WindowsDriver/MSVCPaths.h`.
- Integration role: `COFFPlatform` delegates all VC runtime discovery/loading here, then uses returned imported-library names to call its dynamic-library loader.
- Risks: `DebugVersion` is accepted but unused in visible code; library names and `x64` paths are hard-coded; failure to find toolchains or UCRT surfaces as platform-creation failure; static init ordering is manual and sensitive to symbol availability.
- Study notes: Read this alongside `COFFPlatform` constructor and `setupJITDylib`; the aliasing of `__run_after_c_init` explains why later bootstrap code conditionally calls that symbol.
