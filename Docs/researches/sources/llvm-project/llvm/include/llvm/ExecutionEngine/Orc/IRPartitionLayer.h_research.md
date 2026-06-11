# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRPartitionLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRPartitionLayer.h`
- Purpose: lazy-partitioning IR layer that splits a module into smaller submodules based on requested symbols.
- Important symbols: `GlobalValueSet`, `PartitionFunction`, stock policies `compileRequested` / `compileWholeModule`, `setPartitionFunction`, `emit`, and private helpers `cleanUpModule`, `expandPartition`, `emitPartition`.
- Dependencies / integration: builds on `IRLayer`, `SymbolLinkagePromoter`, and direct IR graph traversal (`Function`, `GlobalAlias`, `Instruction`, etc.). It is the partitioning stage used by `LLLazyJIT` before compile-on-demand.
- Risks / study notes: partitioning policy directly affects code size, compile latency, and correctness of dependency closure. `expandPartition` implies symbol reachability analysis; errors there would manifest as missing definitions at materialization time.
