# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/OrcRTBridge.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/OrcRTBridge.cpp`
Purpose: defines bootstrap symbol names shared between host and executor sides of ORC runtime bridging. It is almost entirely string constants for dylib manager, memory manager, shared memory mapper, memory read/write wrappers, EH-frame actions, GDB/perf/VTune hooks, run-as-* wrappers, and alternate unwind manager hooks. Integration role: ABI contract by symbol name across process boundaries. Risk/study note: these names are effectively wire/ABI surface; renaming breaks bootstrap lookup.
