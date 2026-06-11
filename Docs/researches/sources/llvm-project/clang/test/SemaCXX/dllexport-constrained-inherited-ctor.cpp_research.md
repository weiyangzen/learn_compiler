# Research: sources/llvm-project/clang/test/SemaCXX/dllexport-constrained-inherited-ctor.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllexport-constrained-inherited-ctor.cpp`
Purpose: regression for Windows dllexport propagation with constrained inherited constructors and constrained base methods that should be skipped when constraints fail. Key config is Windows triples with `-fms-extensions -std=c++20`; symbols are `ConstrainedBase<B>`, `ConstrainedChild`, `BaseWithConstrainedMethod<T>`, and `MethodChild`. Integration role: protects class-level DLL attribute propagation from forcing invalid instantiation of constrained-out members; risk is ABI/export machinery ignoring `requires`.
