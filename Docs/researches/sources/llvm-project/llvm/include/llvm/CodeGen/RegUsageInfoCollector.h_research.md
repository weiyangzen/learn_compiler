# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegUsageInfoCollector.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegUsageInfoCollector.h`
Declares `RegUsageInfoCollectorPass`, a new-PM machine pass with only `run` exposed. Dependency is just `MachinePassManager`. Integration role: collector side of interprocedural physical register usage data flow. Study note: behavior and required analyses are entirely out-of-line, so this header only tells you the pass exists, not what it preserves beyond returned `PreservedAnalyses`.
