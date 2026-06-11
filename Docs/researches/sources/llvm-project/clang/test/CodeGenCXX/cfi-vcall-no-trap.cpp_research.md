# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-no-trap.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-no-trap.cpp`
- Purpose: distinguishes full CFI-vcall instrumentation from whole-program-vtables-only assumptions.
- Key pieces: `S1` and `s1f(S1*)`; RUN lines toggle `-fsanitize=cfi-vcall`.
- Integration / risks / study notes: with CFI enabled, real checking remains; with only WPD/WPV, the frontend should emit `llvm.assume(llvm.type.test(...))` instead. Good study file for optimization-only type assumptions.
