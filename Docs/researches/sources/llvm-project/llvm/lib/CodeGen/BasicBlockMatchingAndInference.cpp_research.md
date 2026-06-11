# Research: sources/llvm-project/llvm/lib/CodeGen/BasicBlockMatchingAndInference.cpp

Source group: `group-006274-0eeea2220f69`
Grouped report: `Docs/researches/groups/group-006274-0eeea2220f69_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BasicBlockMatchingAndInference.cpp`
- **Purpose:** Matches stale profile basic blocks to current `MachineBasicBlock`s using hashes, seeds block/edge weights from the matched profile, then infers full CFG weights for Propeller-driven basic-block layout decisions.
- **Core structures:** `StaleMatcher` buckets blocks by opcode hash (`uint16_t`) and picks the lowest `BlendedBlockHash::distance` match. `BasicBlockMatchingAndInference::WeightInfo` stores matched/inferred `BlockWeights` and `EdgeWeights`, keyed later by function name in `ProgramWeightInfo`.
- **Main flow:** `initWeightInfoByMatching` collects current hashes via `MachineBlockHashInfo`, looks up profile hashes/counts from `BasicBlockSectionsProfileReaderWrapperPass`, and accumulates matched block/edge counts, including clone copies. `generateWeightInfoByInference` builds successor lists and runs `SampleProfileInference<MachineFunction>::apply`.
- **Configuration/dependencies:** The only visible knob is `propeller-infer-threshold` (default `0.6`), used in `runOnMachineFunction` to reject inference if too few blocks matched. Pass depends on `MachineBlockHashInfo` and `BasicBlockSectionsProfileReaderWrapperPass`.
- **Integration role:** This is an analysis-only `MachineFunctionPass` (`setPreservesAll`) that produces inferred weights consumed later by `BasicBlockSections` when available.
- **Behavioral edges/risks:** Matching is greedy and local to opcode-hash buckets, so collisions or source drift can map profile counts to the wrong block. The threshold guards against low-coverage matches, but once accepted there is no visible secondary validation of edge consistency before inference.
- **Study notes:** The two concepts to track are “hash-based partial recovery” and “graph completion by inference.” The matching step is intentionally lightweight; the more interesting policy question is how much incorrect matching `SampleProfileInference` can absorb.
