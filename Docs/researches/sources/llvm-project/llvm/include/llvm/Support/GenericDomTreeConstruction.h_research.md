# Research: sources/llvm-project/llvm/include/llvm/Support/GenericDomTreeConstruction.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GenericDomTreeConstruction.h`
Purpose: implements dominator tree construction, incremental maintenance, and verification. Full rebuilds use Semi-NCA; dynamic insert/delete updates use depth-based search algorithms described in the file comment.

Important symbols/configuration: `SemiNCAInfo<DomTreeT>` is the central worker. `InfoRec` holds DFS/Semi/Label/IDom data plus reverse children. `runDFS`, `runSemiNCA`, `FindRoots`, `CalculateFromScratch`, `InsertEdge`, `DeleteEdge`, `ApplyUpdates`, and `Verify` are the core routines. `BatchUpdateInfo` tracks CFG views and whether a batch already forced a rebuild.

Dependencies/integration: tightly coupled to `DominatorTreeBase` internals via friendship. Uses `GraphDiff` snapshots for pre/post CFG views, `children`/`inverse_children`, debug logging, and verification helpers. This is the backend for the public `DomTreeBuilder::*` functions declared in `GenericDomTree.h`.

Risks: algorithmic complexity is data-dependent; worst-case rebuilds and verification can be expensive (`O(N^2)` to `O(N^3)`). Postdom roots are tricky because of infinite loops and virtual root handling; root-set mismatches can force full recalculation. Incremental update correctness depends on balanced/legalized CFG update sequences.

Study notes: separate mentally into four concerns: DFS numbering and Semidoms, root discovery, incremental insertion/deletion cases, and verification. The postdom special cases are where most subtlety lives.
