# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ArgumentPromotion.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ArgumentPromotion.h`
Purpose: CGSCC pass that promotes by-reference arguments into by-value arguments across SCCs and their callers. Important symbols: `ArgumentPromotionPass`, constructor parameter `MaxElements`, `run`. Dependencies: CGSCC/lazy call graph and function/module pass infrastructure. Integration role: classic IPO scalarization transform that can improve optimization visibility after call graph analysis. Risks/study notes: `MaxElements` is the only exposed tuning knob here, constraining how aggressively aggregates/indirect args are exploded.
