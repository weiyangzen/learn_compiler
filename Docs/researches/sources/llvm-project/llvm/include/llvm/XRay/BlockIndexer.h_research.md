# Research: sources/llvm-project/llvm/include/llvm/XRay/BlockIndexer.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/BlockIndexer.h`
- Purpose: `RecordVisitor` that groups FDR records into per-process/per-thread blocks.
- Important symbols: `BlockIndexer`, nested `Block`, `Index`, `CurrentBlock`, `flush`, visitor overloads for all record types.
- Dependencies/config: depends on XRay FDR record model and LLVM `DenseMap`.
- Integration role: structural post-processing pass over decoded FDR logs before printing/analysis.
- Risks: stores raw `WallclockRecord *` and `Record *` pointers inside blocks, so lifetime must be guaranteed by upstream record storage. Grouping logic depends on correct visitor sequencing and explicit `flush()`.
- Study notes: key type is `(ProcessID, ThreadID)`, so blocks are partitioned by both dimensions, not just thread.
