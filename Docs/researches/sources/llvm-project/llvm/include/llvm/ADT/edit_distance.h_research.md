# Research: sources/llvm-project/llvm/include/llvm/ADT/edit_distance.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/edit_distance.h`
Purpose: generic Levenshtein distance over `ArrayRef` sequences rather than just strings. Core APIs are `ComputeMappedEditDistance` and `ComputeEditDistance`; the mapped form allows normalization or projection before comparison, and `AllowReplacements` toggles whether substitution is one edit or insert+remove. Dependencies are `ArrayRef`, `SmallVector`, and `<algorithm>`. Risks/study notes: runtime is still classic dynamic-programming `O(m*n)`, `MaxEditDistance` only provides early bailouts rather than a fully banded algorithm, and the mapping functor is invoked repeatedly inside the inner loop.
