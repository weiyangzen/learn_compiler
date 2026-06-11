# Research: sources/llvm-project/llvm/lib/CodeGen/InlineAsmPrepare.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InlineAsmPrepare.cpp`
- Purpose: IR function pass that prepares non-void `callbr` inline asm for codegen by materializing per-indirect-destination SSA definitions using `llvm.callbr.landingpad`.
- Main symbols: `findCallBrs`, `splitCriticalEdges`, `insertIntrinsicCalls`, `updateSSA`, `processCallBrInst`, `runImpl`, and legacy/new-PM pass wrappers.
- Problem handled: `callbr` outputs are defined at the call site in SSA, but actual machine-level control transfers to indirect labels happen inside user asm, so output register copies for indirect targets must be anchored in those targets rather than before the asm jump.
- Dependencies: uses `DominatorTree`, `SplitKnownCriticalEdge`, `SSAUpdater`, CFG utilities, `IRBuilder`, `Intrinsic::callbr_landingpad`, and optional preserved dominator-tree analysis.
- Transformation flow: finds non-void `CallBrInst`s with uses, splits critical or duplicate indirect edges when needed, inserts `callbr_landingpad` intrinsics at each unique indirect destination, seeds `SSAUpdater` with values available in the callbr block and default destination, and rewrites uses to the landingpad result unless dominated by the default destination.
- SSA rewrite details: uses in the landingpad block are replaced directly with the intrinsic; uses already inside inserted landingpads are skipped; other non-default-dominated uses are rewritten through `SSAUpdater`.
- Integration role: pre-codegen IR canonicalization specifically to make SelectionDAG-style lowering of inline asm `callbr` workable.
- Risks: only targets non-void `callbr` with actual uses; correctness depends on dominance and edge-splitting behavior, and comments suggest this is a framework workaround rather than an ideal permanent representation.
