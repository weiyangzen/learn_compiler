# Research: sources/llvm-project/llvm/include/llvm/ADT/CombinationGenerator.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/CombinationGenerator.h`
Purpose: exhaustive cartesian-product generator over per-variable choice lists, modeled as mixed-radix counting. Core symbols are internal `WrappingIterator`, `performGeneration`, `numCombinations()`, and `generate(function_ref<bool(ArrayRef<choice_type>)>)`; it depends on `ArrayRef`, `SmallVector`, `function_ref`, and `zip/reverse` helpers, and integrates as a callback-driven combinatorics utility. Risks/study notes: empty variable lists are only guarded in debug builds, `numCombinations()` can overflow `size_t`, and generation stores the current combination in a reusable buffer passed as `ArrayRef`.
