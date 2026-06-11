# Research: sources/llvm-project/llvm/lib/CodeGen/MLRegAllocEvictAdvisor.h

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MLRegAllocEvictAdvisor.h`
- Purpose: exposes ABI-visible utilities and constants for eviction-model feature extraction, especially for unit testing. This header is narrower than the `.cpp` and focuses on per-instruction/MBB feature helpers and shape constants.
- Important symbols: `LRStartEndInfo` records live-range span and tensor column position; `extractInstructionFeatures` and `extractMBBFrequency` are marked `LLVM_ABI_FOR_TEST`; `MaxInterferences`, `CandidateVirtRegPos`, `NumberOfInterferences`, `ModelMaxSupportedInstructionCount`, and `ModelMaxSupportedMBBCount` define fixed tensor bounds.
- Integration/risk/study notes: these constants are effectively part of the model contract, so changing them would invalidate trained models and tests. The comments make clear that truncation is intentional: only a capped number of instructions/MBBs are representable, so feature completeness is probabilistic rather than guaranteed.
