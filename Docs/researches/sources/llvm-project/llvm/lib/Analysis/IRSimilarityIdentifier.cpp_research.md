# Research: sources/llvm-project/llvm/lib/Analysis/IRSimilarityIdentifier.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/IRSimilarityIdentifier.cpp`
- Purpose: finds repeated, structurally similar IR regions by mapping instructions to integers, building a suffix tree over the mapped stream, then refining repeated substrings with operand/control-flow structure checks.
- Important symbols/config:
  - CLI knobs: `DisableBranches`, `DisableIndirectCalls`, `MatchCallsByName`, `DisableIntrinsics`.
  - Per-instruction model: `IRInstructionData` with operand capture, normalized compare predicates, relative branch/PHI block locations, optional callee name.
  - Mapping layer: `IRInstructionMapper::{convertToUnsignedVec,mapToLegalUnsigned,mapToIllegalUnsigned}`.
  - Candidate logic: `IRSimilarityCandidate` constructor, `compareStructure`, canonical-number builders, `overlap`.
  - Top-level driver: `IRSimilarityIdentifier::{populateMapper,findCandidates,findSimilarity}` plus wrapper/analysis/printer passes.
- Dependencies:
  - `SuffixTree`, `DenseMap`, `SetOperations`, `Intrinsics`, pass initialization APIs.
  - Relies on instruction classification from `InstClassifier` owned by the mapper.
- Integration role:
  - Converts whole modules into a token stream with illegal sentinels separating unmatched regions/basic blocks/functions.
  - Groups repeated substrings into structural similarity groups suitable for downstream outlining or diagnostics.
- Risks/quirks visible here:
  - Structural matching is stricter than opcode equality: operand numbering, commutativity constraints, PHI/branch relative block positions, and optional callee-name checks must all line up.
  - Call handling is biased toward `CallInst`; several code paths do not generalize to all `CallBase` forms.
  - Matching behavior is heavily controlled by hidden flags, so results can vary significantly by configuration.
- Study notes:
  - Compare predicates are normalized by swapping “greater-than” style predicates to their consistent counterpart and reversing operands.
  - Canonical numbering lets later candidates inherit an established value mapping from earlier or larger structurally matched regions.
