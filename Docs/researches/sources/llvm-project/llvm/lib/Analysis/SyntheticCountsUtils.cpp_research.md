# Research: sources/llvm-project/llvm/lib/Analysis/SyntheticCountsUtils.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/SyntheticCountsUtils.cpp`
- Purpose: generic SCC-aware propagation of synthetic entry counts across call graphs.
- Important symbols: `SyntheticCountsUtils<CallGraphType>::propagateFromSCC`, `propagate`, and explicit instantiations for `const CallGraph *` and `ModuleSummaryIndex *`.
- Dependencies/configuration: uses `DenseSet`, `DenseMap`, SCC iteration, graph traits (`children_edges`, `edge_dest`), and callback types `GetProfCountTy` / `AddCountTy`.
- Integration role: shared utility for count propagation on both IR call graphs and summary indexes.
- Risks: only propagates when `GetProfCount` returns a value; SCC-internal updates are batched to avoid order dependence, but semantics still depend on caller-provided count extraction/addition logic.
- Study notes: traversal is reverse of `scc_iterator` output so propagation runs top-down on SCC DAGs.
