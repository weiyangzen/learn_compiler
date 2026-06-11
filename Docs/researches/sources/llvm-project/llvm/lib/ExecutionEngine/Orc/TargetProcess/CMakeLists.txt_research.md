# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/CMakeLists.txt

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/CMakeLists.txt`
Purpose: declares the `LLVMOrcTargetProcess` component library for executor-side/bootstrap/runtime helpers. Important configuration includes optional `rt` linkage on Unix, optional Intel JIT profiling support with extra include dirs, and linked components `BinaryFormat`, `Object`, `OrcShared`, `Support`, `TargetParser`, plus profiling component if enabled. Integration role: target-side support library used by remote executors and in-process bootstrap flows. Study note: build toggles here directly gate features like VTune support and platform-specific runtime helpers.
