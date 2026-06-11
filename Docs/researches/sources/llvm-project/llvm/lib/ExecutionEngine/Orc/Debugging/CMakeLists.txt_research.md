# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/CMakeLists.txt

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/CMakeLists.txt`
- Purpose: Defines the `LLVMOrcDebugging` component library and its link requirements.
- Important symbols/configuration: Conditionally links `rt` on Unix hosts with `HAVE_LIBRT`; builds sources `DebugInfoSupport.cpp`, `DebuggerSupport.cpp`, `DebuggerSupportPlugin.cpp`, `ELFDebugObjectPlugin.cpp`, `LLJITUtilsCBindings.cpp`, `PerfSupportPlugin.cpp`, and `VTuneSupportPlugin.cpp`; links components `BinaryFormat`, `DebugInfoDWARF`, `JITLink`, `Object`, `OrcJIT`, `OrcShared`, `Support`, and `TargetParser`.
- Dependencies: Pulls in pthread support via `${LLVM_PTHREAD_LIB}` and optional `${rt_lib}`.
- Integration role: This is the build-unit definition for ORC debugging/profiling support plugins and C bindings.
- Risks: Platform-dependent `rt` linking is host-based, not target-based; omitted sources here would silently exclude features from the library.
- Study notes: Useful as an index of the debugging-related implementation files and their required LLVM subsystems.
