# Research: sources/llvm-project/llvm/include/llvm/Analysis/IRSimilarityIdentifier.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/IRSimilarityIdentifier.h`
- Purpose: end-to-end framework for mapping IR to numeric sequences, finding repeated/similar regions, and grouping structurally similar candidates.
- Important symbols: `IRInstructionData`, `IRInstructionMapper`, `IRSimilarityCandidate`, `IRSimilarityIdentifier`, `SimilarityGroup(List)`, plus new/legacy pass wrappers.
- Dependencies: `InstVisitor`, `DenseMap`, `DenseSet`, bump allocators, IR instruction classes, pass managers.
- Integration role: wraps instructions with normalized structural metadata, hashes them to integers, then identifies repeated candidate regions and partitions them by structural equivalence.
- Risks/study notes: many behavioral knobs are exposed: whether branches, intrinsics, indirect calls, musttail calls, or callee names participate in matching. The header documents several explicit unsupported/illegal instruction classes, so similarity results are intentionally scoped and bounded by those exclusions.
