# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.cpp`
Implements packet legality checking for Hexagon MC bundles by collecting defs/uses/predicate state and running a suite of rule checks covering `.new` consumers, predicate timing, register conflicts, read-only registers, slot pressure, shuffle validity, hardware loops, branch-count restrictions, HVX tmp destinations, reverse vector pairs, and accumulator/tmp interactions. Important symbols include `RelaxNVChecks`, `init`, `registerProducer`, `check*` methods, and the internal sets/maps (`Defs`, `TmpDefs`, `NewPreds`, `LatePreds`, `ReversePairs`); it depends on `HexagonMCInstrInfo`, `HexagonMCShuffler`, register alias iteration, and subtarget feature bits. Risks/study notes: the logic is feature/version-sensitive and dense, some conditions only warn, alias/subregister handling is subtle, and changes in descriptor metadata can silently change validation behavior.
