# Research: sources/llvm-project/llvm/include/llvm/CodeGen/BasicBlockMatchingAndInference.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/BasicBlockMatchingAndInference.h`
- Purpose: machine-function pass that matches profiled basic blocks and infers missing block/edge weights.
- Important symbols: internal maps `BlockWeightMap`, `EdgeWeightMap`, `BlockEdgeMap`; `WeightInfo`; pass entrypoints `runOnMachineFunction`, `getWeightInfo`, plus helpers `initWeightInfoByMatching` and `generateWeightInfoByInference`.
- Dependencies/integration: builds on `BasicBlockSectionsProfileReader` and sample-profile inference utilities.
- Risks/study notes: stores per-program results in `StringMap<WeightInfo>`, so pass behavior depends on stable function naming; inference quality is bounded by the matched seed data.
