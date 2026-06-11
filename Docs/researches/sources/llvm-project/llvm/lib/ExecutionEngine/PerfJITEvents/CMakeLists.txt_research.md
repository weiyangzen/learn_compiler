# Research: sources/llvm-project/llvm/lib/ExecutionEngine/PerfJITEvents/CMakeLists.txt

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/PerfJITEvents/CMakeLists.txt`
Purpose: declares the `LLVMPerfJITEvents` component library containing `PerfJITEventListener.cpp`. It links against `CodeGen`, `Core`, `DebugInfoDWARF`, `ExecutionEngine`, `Object`, and `Support`, and explicitly depends on `LLVMCodeGen`. Integration role: profiling/listener-side support separate from ORC target-process perf dump code. Study note: this target sits adjacent to, not inside, the ORC shared/target-process libraries, so profiler event support is split across build components.
