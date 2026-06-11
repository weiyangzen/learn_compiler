# Research: sources/llvm-project/clang/test/CodeGenCXX/const-global-linkage.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-global-linkage.cpp`
Tests emission/linkage rules for namespace-scope `const` and `const volatile` scalars and arrays, distinguishing omitted symbols, internal constants, and externally visible constants. Important symbols are `x/y/z` and `z1/z2/z3`; study note: this protects ODR/use-based emission behavior, not runtime execution.
