# Research: sources/llvm-project/clang/test/SemaCXX/lambda-conversion-op-cc.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-conversion-op-cc.cpp`
Purpose: ABI-focused test for lambda conversion operators to function pointers under different calling conventions, default calling-convention options, and generic lambdas. Symbols/config: lambdas `normal`, `vectorcall`, optional `thiscall`, `cdecl`, generic versions, many pointer initializations under `BAD_CONVERSION` / `BAD_VEC_CONVERS`, and large `FileCheck` AST expectations. Dependencies/integration: spans Sema, AST types, and ABI lowering of synthesized `operator T(*)()` and `__invoke`. Risks/study: generic lambdas are the subtle part because conversion operator templates and instantiated specializations must carry the right calling convention separately from `operator()`.
