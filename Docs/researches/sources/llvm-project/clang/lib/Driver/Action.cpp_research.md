# Research: sources/llvm-project/clang/lib/Driver/Action.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/Driver/Action.cpp`
- Purpose: Implements the driver’s action graph nodes and offloading metadata propagation.
- Important symbols/config: `Action::getClassName`, `propagateDeviceOffloadInfo`, `propagateHostOffloadInfo`, `propagateOffloadInfo`, `getOffloadingKindPrefix`, `GetOffloadingFileNamePrefix`, `GetOffloadKindName`, plus constructors/anchors for `InputAction`, `BindArchAction`, `OffloadAction`, and all `JobAction` subclasses.
- Dependencies: Driver action/type abstractions, LLVM assertions/unreachable handling.
- Integration role: This is the core data model for compilation phases. The driver builds an action DAG from inputs through preprocessing/compilation/linking/offload bundling, and offload-aware actions propagate host/device context through the graph.
- Risks: Offload propagation assumes consistency and asserts aggressively on mixed host/device state; `DeviceDependences::add(..., unsigned OffloadKindMask)` expands masks into multiple entries, which can change cardinality relative to action lists.
- Study notes: The offload methods matter more than the many trivial constructors. `OffloadAction` encodes how host and device pipelines are tied together.
