# Research: sources/llvm-project/llvm/lib/CodeGen/RDFLiveness.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RDFLiveness.cpp`
- Purpose: computes block live-ins and kill flags from the RDF graph, following a dominance/frontier-based algorithm and extra handling for phi reachability.
- Important symbols/config: hidden option `MaxRecNest`; main routines `computePhiInfo`, `computeLiveIns`, `resetLiveIns`, `resetKills`, `traverse`; reaching-def utilities `getAllReachingDefs`, `getAllReachingDefsRecImpl`, `getNearestAliasedRef`, `getAllReachedUses`. Internal maps include `RealUseMap`, `PhiLON`, `PhiLOX`, `LiveMap`, `IIDF`, and `NBMap`.
- Dependencies/integration: depends on `RDFGraph`, `RDFRegisters`, machine dominator tree/frontier, and machine CFG/live-in APIs. The implementation works with lane masks and alias-aware register aggregates rather than plain register numbers.
- Risks/study notes: phi handling is the hard part: the code distinguishes “real” uses from phi plumbing, propagates use sets upward through phi chains with intervening-def subtraction, and limits recursive expansion with `MaxRecNest`; kill recalculation is physreg-only and reconstructs liveness backward from block/successor live-ins, so mismatches in RDF graph quality or lane-mask modeling will surface here.
