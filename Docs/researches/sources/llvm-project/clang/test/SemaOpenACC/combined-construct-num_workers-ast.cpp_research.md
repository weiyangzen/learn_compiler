# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_workers-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_workers-ast.cpp`
Purpose: AST coverage for `num_workers` on combined loops. Important symbols/config: integral-returning functions, enum-returning function, `CorrectConvert`, template `TemplUses(T,U)`, dependent static members/types, and instantiated `HasInt` conversions. Dependencies/integration: validates AST storage for direct, dependent, and user-defined-conversion operands on both `parallel` and `kernels` combined loops. Risks/study notes: strong reference for how unresolved constructions like `typename U::IntTy{}` appear before instantiation.
