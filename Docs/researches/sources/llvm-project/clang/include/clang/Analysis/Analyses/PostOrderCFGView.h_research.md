# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/PostOrderCFGView.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/PostOrderCFGView.h`
- Purpose: provides a post-order traversal view over `CFGBlock`s for analyses that want stable reverse-topological processing.
- Important symbols: `PostOrderCFGView` stores `Blocks` plus a `DenseMap` block-to-order index; `CFGBlockSet` is a `BitVector`-backed visited set keyed by block ID; `BlockOrderCompare` orders blocks by recorded post-order.
- Dependencies/integration: built from `AnalysisDeclContext` and `CFG`; used by higher-level analyses such as thread-safety helpers that need one-pass CFG walks.
- Risks/study notes: correctness assumes `CFGBlock::getBlockID()` is dense and stable; `begin()/end()` intentionally use reverse iterators over the stored vector, so consumers should not assume storage order equals exposed iteration order.
