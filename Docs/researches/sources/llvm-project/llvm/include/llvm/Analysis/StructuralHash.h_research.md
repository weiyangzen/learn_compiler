# Research: sources/llvm-project/llvm/include/llvm/Analysis/StructuralHash.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/StructuralHash.h`
Purpose: declares a printer pass for module structural hashes. Important symbols: `StructuralHashOptions` (`None`, `Detailed`, `CallTargetIgnored`) and `StructuralHashPrinterPass::run`. Dependencies are minimal (`PassManager.h`), so hashing implementation lives elsewhere and this header only exposes the pass API. Risk/study note: option naming implies materially different hash stability/collision tradeoffs, especially whether call targets contribute to the hash.
