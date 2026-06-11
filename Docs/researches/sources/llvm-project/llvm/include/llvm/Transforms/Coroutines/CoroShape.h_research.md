# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroShape.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroShape.h`
Purpose: captures the discovered “shape” of a coroutine and stores ABI-specific lowering state. Important symbols: `coro::ABI` enum, `Shape` fields collecting coroutine intrinsics, analysis/cleanup/init methods, per-ABI storage unions, type/query helpers, and `emitAlloc`/`emitDealloc`. Dependencies: IR builder/pass manager, `CoroInstr.h`, optional `CallGraph`. Integration role: central shared state object passed across coroutine lowering stages. Risks/study notes: `Shape` uses a union of lowering-specific structs, so correct `ABI` selection/init order is critical; comparison/order helpers often ignore deployment-like nuance and focus on lowering mechanics.
