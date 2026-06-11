# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LICM.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LICM.h`
Purpose: declares loop-invariant code motion for single loops and loop nests. Key symbols: CLI-exposed globals `SetLicmMssaOptCap`/`SetLicmMssaNoAccForPromotionCap`, `LICMOptions`, `LICMPass`, `LNICMPass`, `printPipeline`. Dependencies: loop analysis manager and command-line options. Integration: canonical loop optimization pass with MemorySSA tuning caps and speculation control surfaced as explicit options. Risks/study notes: CLI globals are part of pass behavior; promotion/speculation limits are visible performance knobs.
