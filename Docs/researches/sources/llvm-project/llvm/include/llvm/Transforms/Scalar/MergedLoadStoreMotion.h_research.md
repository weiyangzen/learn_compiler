# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MergedLoadStoreMotion.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MergedLoadStoreMotion.h`
Purpose: declares load/store hoisting/sinking across diamond CFGs. Key symbols: `MergedLoadStoreMotionOptions` with `SplitFooterBB`, `MergedLoadStoreMotionPass`, `printPipeline`. Dependencies: function PM and `function_ref`. Integration: CFG-local memory-motion optimization pass with explicit footer-splitting policy. Risks/study notes: diamond-only algorithm per comments; splitting option affects CFG shape and downstream passes.
