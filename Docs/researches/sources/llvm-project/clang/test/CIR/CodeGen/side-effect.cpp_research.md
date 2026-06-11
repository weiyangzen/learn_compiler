# Research: sources/llvm-project/clang/test/CIR/CodeGen/side-effect.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/side-effect.cpp`
Purpose: checks CIR-side modeling of function purity/constness and the matching LLVM memory effects. Important symbols are `__attribute__((pure))`, `__attribute__((const))`, CIR `side_effect(pure|const)`, and LLVM attributes like `memory(read)` vs `memory(none)`. Integration role: this guards front-end attribute lowering on both function definitions and call sites. Risks/study notes: the comment notes current printing is rough, so this is mostly about semantic attachment rather than pretty IR.
