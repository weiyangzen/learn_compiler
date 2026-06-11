# Research: sources/llvm-project/llvm/lib/CodeGen/EdgeBundles.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/EdgeBundles.cpp`
- Purpose: computes the `EdgeBundles` CFG-edge equivalence classes used by later codegen analyses/visualization.
- Important symbols/config: `EdgeBundles::init()` builds union-find classes over “incoming” and “outgoing” edge nodes per block; `ViewEdgeBundles` enables Graphviz visualization; `Blocks` stores reverse bundle-to-block mapping.
- Dependencies: relies on `MachineFunction`, `MachineBasicBlock` successor iteration, LLVM pass registration, and `GraphWriter` specialization via `WriteGraph<>`.
- Integration role: exposed through both `EdgeBundlesAnalysis` (new PM) and `EdgeBundlesWrapperLegacy`; invalidation is tied to CFG preservation.
- Risks: bundle numbering assumes stable `MachineBasicBlock::getNumber()`/`getNumBlockIDs()`; analysis becomes stale after CFG edits unless preserved correctly.
- Study notes: the model is bipartite-like: each block contributes two endpoints (`2*n` incoming, `2*n+1` outgoing), and joins propagate along CFG edges.
