# Research: sources/llvm-project/clang/test/CIR/CodeGen/trivial-ctor-const-init.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/trivial-ctor-const-init.cpp`
Purpose: tests constant initialization of globals whose constructors are trivial or whose initializer can be represented as zeroed storage, plus emitted dynamic init where a constructor call is still required. Important symbols are `StructWithDefaultCtor`, `StructWithCtorArg`, globals `defCtor` and `withArg`, and `__cxx_global_var_init`; CIR checks assert zero-initialized globals and a runtime constructor call for `withArg` using a temporary `double`. Dependencies: C++11 on `x86_64` with CIR/LLVM/OGCG comparisons. Integration role: it verifies the split between static initialization data and emitted global-init functions. Risk/study note: `withArg = 0.0` is a useful study case because the storage is zero-initialized yet the constructor call is still required semantically.
