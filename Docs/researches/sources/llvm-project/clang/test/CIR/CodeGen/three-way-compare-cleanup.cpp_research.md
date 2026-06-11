# Research: sources/llvm-project/clang/test/CIR/CodeGen/three-way-compare-cleanup.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/three-way-compare-cleanup.cpp`
Purpose: focuses on cleanup correctness when a temporary object participates in a three-way comparison. Important symbols are local `std::strong_ordering`, `Holder`, and `three_way_cmp_with_temp`; the CIR check asserts a `cir.cleanup.scope` around conversion and comparison so `Holder::~Holder` runs on the normal cleanup path. Dependencies are minimal: C++20, CIR only, no LLVM cross-checks. Integration role: it guards lifetime/cleanup sequencing in the presence of comparison lowering, which can otherwise duplicate or move evaluation. Risk/study note: because it checks only CIR, it is primarily about structured-region generation before downstream lowering.
