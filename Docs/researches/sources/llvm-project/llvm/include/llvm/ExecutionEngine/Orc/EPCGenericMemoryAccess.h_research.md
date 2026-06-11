# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericMemoryAccess.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericMemoryAccess.h`
- Purpose: `MemoryAccess` implementation that performs executor memory reads/writes through EPC wrapper calls.
- Important symbols: `FuncAddrs` enumerates every supported primitive/buffer/string read and write entrypoint; each override issues `callSPSWrapperAsync` with explicit SPS signatures and adapts `(Error, Result)` callbacks into `Expected<...>`.
- Dependencies / integration: tightly coupled to `ExecutorProcessControl`, SPS serialization tags from shared ORC runtime types, and `MemoryAccess` async contract. It is the generic remote-memory transport used by higher-level ORC components.
- Risks / study notes: every operation is an RPC with per-call marshalling overhead; all correctness depends on local SPS signatures staying identical to executor-side wrappers. The code is very repetitive, which makes signature drift an obvious maintenance risk.
