# Research: sources/llvm-project/llvm/lib/Analysis/CtxProfAnalysis.cpp

Source group: `group-006251-19bdb27b50c9`
Grouped report: `Docs/researches/groups/group-006251-19bdb27b50c9_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CtxProfAnalysis.cpp`
- Purpose: loads contextual PGO profiles, associates them with IR instrumentation, reconstructs BB/edge/select counts inside functions, and exposes flattened or context-sensitive views for IPO consumers.
- Important symbols/configuration: `UseCtxProfile` selects the profile file; `ForceIsInSpecializedModule` overrides module classification; `AssignGUIDPass` stamps/reads function GUID metadata. `ProfileAnnotatorImpl` is the core propagation engine, modeling `BBInfo` and `EdgeInfo`, reconstructing unknown counts, and deriving branch/select profiles. `CtxProfAnalysis::run` loads `PGOCtxProfileReader` output, trims roots based on module naming, and populates `PGOContextualProfile::FuncInfo`. `PGOContextualProfile::{initIndex, update, visit, flatten, flattenVirtCalls}` provide indexed traversal and aggregation.
- Dependencies: strong ties to instrprof IR intrinsics (`InstrProfIncrementInst`, `InstrProfIncrementInstStep`, `InstrProfCallsite`), module/function GUIDs, CFG traversal, and profile reader YAML/binary structures.
- Integration role: this is the bridge between raw contextual-profile data and optimization passes that need per-context call/edge/counter information, including indirect call promotion candidate discovery.
- Risks: numerous assertions assume instrumentation/profile consistency. Module-root detection is currently heuristic via module filename parsing. Non-exiting CFG shapes and missing select profiles in hot blocks are treated as unsupported/assert conditions. Counter propagation assumes excluded edges only for specific coroutine suspend-exit cases.
- Study notes: follow the lifecycle in order: load raw profiles, identify applicable roots, build `FuncInfo`, construct `ProfileAnnotator` from function counters, then use flatten/visit/update helpers. The `BBInfo` unknown-edge accounting is the critical local algorithm.
