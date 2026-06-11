# Research: sources/llvm-project/clang/test/CIR/Lowering/global-var-simple.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/global-var-simple.cpp`
Purpose: broad global-variable lowering matrix for integer, floating, pointer, function-pointer, `_BitInt`, and character types. Important symbols: many globals from `c` through `fpvar`; comments note known mismatches with OGCG for `_BitInt` layout/alignment. Dependencies/integration: regression coverage for LLVM type selection and initializers in CIR lowering. Risks/study notes: the explicit “incorrect IR lowering” note makes this a live discrepancy tracker, not just a conformance test.
