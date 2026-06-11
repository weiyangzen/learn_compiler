# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/IRNormalizer.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/IRNormalizer.h`
- Purpose: declares a function pass that rewrites LLVM IR into a more normalized canonical form.
- Important symbols/config: `IRNormalizerOptions` with `PreserveOrder`, `RenameAll`, `FoldPreOutputs`, `ReorderOperands`; `IRNormalizerPass` stores options immutably and exposes `run(...) const`.
- Dependencies/integration: function-level optional pass, likely useful for testing/diffing/IR comparison.
- Risks/study notes: options change semantic-adjacent presentation details like renaming and operand reordering; “fold pre-outputs” suggests normalization may alter instruction structure, not just names.
