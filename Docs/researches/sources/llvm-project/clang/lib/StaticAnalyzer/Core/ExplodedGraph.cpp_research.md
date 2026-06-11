# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExplodedGraph.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExplodedGraph.cpp`
- Purpose: implements analyzer graph nodes/graph storage, node reclamation, diagnostics-oriented statement lookup, and graph trimming.
- Important symbols:
  - reclamation logic: `shouldCollect`, `collectNode`, `reclaimRecentlyAllocatedNodes`.
  - `ExplodedNode::NodeGroup`: compact predecessor/successor storage using pointer-or-vector representation.
  - diagnostic helpers: `getCFGBlock`, `getStmtForDiagnostics`, `getNextStmtForDiagnostics`, `getPreviousStmtForDiagnostics`, `getCurrentOrPreviousStmtForDiagnostics`.
  - graph creation: `getNode`, `createUncachedNode`.
  - `trim(...)`: two-pass sink-to-root reduction preserving forward/inverse node maps.
- Dependencies: AST stmt/expr classes, `ProgramPoint`, `CallEvent`, `ProgramState`, `ParentMap`, LLVM folding sets and pointer unions.
- Integration role: persistent state-space graph backing symbolic execution, bug paths, and pruning/compaction.
- Risks:
  - reclamation criteria are subtle and tuned for diagnostic quality; changing them can reduce memory but harm path notes or re-execution behavior.
  - `trim` is explicitly described as overcomplicated two-pass legacy logic.
  - `getStmtForDiagnostics` special-cases autosynthesized bodies by walking up to the first real call site.
- Study notes: `shouldCollect` is the key policy function; it encodes which nodes are semantically expendable versus needed for replay and diagnostics.
