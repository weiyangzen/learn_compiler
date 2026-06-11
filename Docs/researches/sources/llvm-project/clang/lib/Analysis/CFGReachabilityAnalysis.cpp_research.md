# Research: sources/llvm-project/clang/lib/Analysis/CFGReachabilityAnalysis.cpp

Source group: `group-004844-446e6188af78`
Grouped report: `Docs/researches/groups/group-004844-446e6188af78_research.md`

## `sources/llvm-project/clang/lib/Analysis/CFGReachabilityAnalysis.cpp`
- Purpose: provides reverse reachability queries between CFG blocks, cached per destination block.
- Important symbols: `CFGReverseBlockReachabilityAnalysis::isReachable()` memoizes by destination block ID; `mapReachability()` walks predecessors from `Dst` and fills a `BitVector`-backed reachable set.
- Dependencies: uses `CFGBlock` predecessor iteration and block IDs, plus LLVM `BitVector`; interface comes from `clang/Analysis/Analyses/CFGReachabilityAnalysis.h`.
- Integration role: supports clients that repeatedly ask “can `Src` reach `Dst`?” without recomputing a full graph search each time for the same destination.
- Risks/limitations: analysis is flow-sensitive at block granularity but mostly path-insensitive; it skips null predecessors and does not model feasibility beyond CFG connectivity. Caching is destination-centric, so worst-case memory grows with the number of queried destinations.
- Study notes: `Dst -> Dst` is not marked reachable unless `Dst` is rediscovered through a predecessor cycle; that behavior is explicit in `firstRun`.
