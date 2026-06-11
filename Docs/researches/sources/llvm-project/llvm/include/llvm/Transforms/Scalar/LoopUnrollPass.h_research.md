# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopUnrollPass.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopUnrollPass.h`
Purpose: declares full-unroll and general unroll passes plus option bundle. Key symbols: global `ForgetSCEVInLoopUnroll`, `LoopFullUnrollPass`, `LoopUnrollOptions` with many optional flags and `FullUnrollMaxCount`, `LoopUnrollPass`, `printPipeline`. Dependencies: loop/function PM, command-line, `std::optional`. Integration: main unrolling API surface, with explicit control over partial/runtime/peeling/upper-bound/profile-based peeling and SCEV invalidation strategy. Risks/study notes: many policy knobs materially affect compile time and code growth; loop pass vs. function pass split reflects differing analysis needs.
