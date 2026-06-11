# Research: sources/llvm-project/clang/test/CIR/CodeGen/three-way-cmp.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/three-way-cmp.cpp`
Purpose: tests `<=>` lowering in C++20 for built-in strong and partial orderings plus a defaulted memberwise comparison that returns `std::strong_ordering`. Important symbols are `three_way_strong`, `three_way_partial`, `Member`, `HasMember`, and the pseudo-ordering method `_ZNK9HasMemberssERKS_`; pre-lowering CIR checks `cir.cmp3way` with `#cir.cmp3way_info`, while post-lowering checks expect explicit compare/select chains. Dependencies include `./Inputs/std-compare.h`, MLIR before/after dumps around `cir-lowering-prepare`, and LLVM/OGCG comparisons. Integration role: it verifies both the high-level CIR op and its expansion into concrete control/data flow, including library ordering objects and synthesized defaulted comparison logic. Risk/study note: this file mixes language semantics with libc++ representation assumptions, so it is sensitive to both CIR transformations and the comparison support header model.
