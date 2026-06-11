# Research: sources/llvm-project/clang/test/SemaOpenACC/sub-array-ast.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/sub-array-ast.cpp`
Purpose: AST dump coverage for OpenACC array-section syntax in clauses like `private(...)`. Important symbols: `returns_3`, `Func`, template `Templ<T,I,CEArray>`; bases include fixed arrays, VLAs, pointers, and NTTP array references. Dependencies: `-ast-dump`, `FileCheck`, PCH. Integration role: proves Clang builds `ArraySectionExpr` consistently across array decay, VLAs, pointer bases, dependent NTTP references, and template substitution. Risks: many checks assert exact decay behavior (`ArrayToPointerDecay` vs `LValueToRValue`), so AST implementation changes are noisy. Study notes: useful map of how base category changes the emitted AST around `ArraySectionExpr`.
