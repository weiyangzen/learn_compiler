# Research: sources/llvm-project/llvm/lib/CodeGen/BreakFalseDeps.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BreakFalseDeps.cpp`
- Purpose: mitigates false physical-register dependencies after RA by retargeting undef uses or inserting target-specific dependency breakers for partial defs/undef reads.
- Important symbols/configuration: `BreakFalseDeps` pass requires `ReachingDefInfoWrapperPass` and `NoVRegs`; key methods are `processDefs`, `pickBestRegisterForUndef`, `shouldBreakDependence`, and the expensive backward pass `processUndefReads`.
- Dependencies/integration: uses `ReachingDefInfo` clearance metrics, `RegisterClassInfo` register ordering, `LivePhysRegs` for exact backward liveness, and target hooks `getUndefRegClearance`, `getPartialRegUpdateClearance`, `breakPartialRegDependency`.
- Risks/study notes: only reachable blocks are processed because `ReachingDefAnalysis` ignores dead ones; min-size functions skip instruction-inserting fixes; renamability, tied operands, and multi-root regunits block some rewrites, so behavior is intentionally conservative.
