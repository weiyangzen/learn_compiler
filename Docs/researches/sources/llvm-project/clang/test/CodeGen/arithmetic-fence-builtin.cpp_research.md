# Research: sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.cpp

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.cpp`
Purpose: C++ template version of arithmetic-fence lowering, ensuring template instantiation preserves the fenced `fadd` path. Important symbols/config: template `addAF`, `addit(float,float)`, and instantiated function `_Z5addAFIfET_S0_S0_`; integration is C++ template CodeGen plus the same builtin lowering as the C test. Risks/study notes: verifies that the frontend emits the intrinsic inside the instantiated template body, not by some caller-side rewrite.
