# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeDbgValue.h

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeDbgValue.h`
- Purpose: carries debug-location/value metadata through SDISel before final `DBG_VALUE` / label emission.
- Important symbols: `SDDbgOperand` union-like value carrier with kinds `SDNODE`, `CONST`, `FRAMEIX`, `VREG`; `SDDbgValue` storing location operands, extra SDNode dependencies, `DIVariable`, `DIExpression`, `DebugLoc`, order, indirect/variadic flags, invalidated/emitted state; `SDDbgLabel` for dbg labels.
- Dependencies: forward-declared debug IR nodes, `Register`, `DebugLoc`, `BumpPtrAllocator`, `ArrayRef`/`SmallVector` idioms.
- Integration role: `ScheduleDAGSDNodes::EmitSchedule` consults these objects when mapping scheduled SDNode results to machine debug instructions. `Order` is the source-order anchor for later placement.
- Risks: lifetime is allocator-based and intentionally non-owning; copy ctor, assignment, and destructor are deleted because arrays are bump-allocated and never individually freed. Consumers must respect `isInvalidated`/`isEmitted` to avoid stale or duplicate debug emission.
- Study notes: `getSDNodes()` defines the dependency model for a debug value: all `SDNODE` location ops plus `AdditionalDependencies`. Variadic locations are allowed only when not indirect.
