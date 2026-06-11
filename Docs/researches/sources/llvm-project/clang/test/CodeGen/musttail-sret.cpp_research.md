# Research: sources/llvm-project/clang/test/CodeGen/musttail-sret.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/musttail-sret.cpp`
Purpose: verifies `[[clang::musttail]]` remains legal with hidden `sret`, indirect calls, complex return, and `_BitInt(100)` across ARM, AArch64, x86, and x64. Important symbols are `Big`, `ReallyBig`, `FunctionPointers`, and `F1`-`F10`; checks ensure no `alloca` and exact musttail call signatures. Integration role is tail-call legality in ABI lowering; risk is hidden temporaries or signature mismatch defeating musttail.
