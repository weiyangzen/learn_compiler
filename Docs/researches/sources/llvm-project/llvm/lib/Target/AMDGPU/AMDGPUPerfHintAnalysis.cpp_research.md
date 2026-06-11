# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPerfHintAnalysis.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPerfHintAnalysis.cpp`
Purpose: function/kernel-level heuristic analysis for memory-boundedness and whether a kernel may benefit from wave limiting to reduce cache thrash.

Important symbols/configuration:
- Hidden CLI knobs: `MemBoundThresh`, `LimitWaveThresh`, `IAWeight`, `LSWeight`, `LargeStrideThresh`.
- `AMDGPUPerfHint` does per-function scanning and accumulates `FuncInfo` costs.
- `getMemoryInstrPtrAndType` normalizes loads/stores/atomics/mem intrinsics into pointer+type.
- `isIndirectAccess` recursively walks pointer-producing IR to detect global-memory accesses derived from loaded values.
- `isLargeStride` compares current memory access base+offset against `LastAccess` per basic block.
- `isGlobalLoadUsedInBB` and `HasDenseGlobalMemAcc` are separate heuristics that can force memory-bound classification.

Dependencies/integration:
- Uses IR-level analyses/utilities: call graph SCC traversal, lazy call graph, data layout, value tracking, target lowering legality checks.
- Old PM runs as `CallGraphSCCPass`; new PM runs over `LazyCallGraph` ref-SCCs.
- Adds function attrs `amdgpu-memory-bound` and `amdgpu-wave-limiter`.

Risks:
- New-PM path skips multi-node SCCs (`if (SCC.size() != 1) continue`), so recursive/mutually recursive groups are effectively ignored there.
- Cost propagation through callees depends on `FIM` already containing callee info; comments admit legacy SCC-state coupling.
- Large-stride heuristic is local to sequential accesses within one basic block and one remembered base.
- Dense-global-memory heuristic divides by `B.size()` and assumes instruction count is the right denominator.

Study notes:
- `isMemBound` is intentionally broader than raw ratio: dense global loads override the threshold.
- `needLimitWave` weights indirect and large-stride memory more heavily than regular memory ops.
