# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/OrcRTBootstrap.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/OrcRTBootstrap.cpp`
Purpose: exports executor-side bootstrap wrapper functions for raw memory access and host-style function execution. Important helpers are templated `writeUIntsWrapper`, `readUIntsWrapper`, pointer/buffer/string wrappers, `runAsMainWrapper`, `runAsVoidFunctionWrapper`, `runAsIntFunctionWrapper`, and `rt_bootstrap::addTo`, which registers all bootstrap symbol names. Dependencies include shared wrapper-function SPS machinery, target execution utils, and bridge-name constants. Study note: these are low-level ABI endpoints; argument serialization signatures must stay aligned with client-side wrapper calls.
