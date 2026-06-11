# Research: sources/llvm-project/clang/test/DebugInfo/CXX/limited-ctor.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/limited-ctor.cpp`
Exercises `-debug-info-kind=constructor` heuristics for when class debug types are emitted as full definitions versus `DIFlagFwdDecl`, using boundary cases `A` through `VTableAndCtor` plus lambdas, deleted/trivial/`constexpr` ctors, retained types, and an Itanium-only vtable+ctor case. It integrates through `FileCheck` on `DICompositeType`, `DICompileUnit.retainedTypes`, and `DISubprogram`; the main regression risk is constructor-homing changing type completeness or lambda treatment, so the most instructive study points are `B`, `H/J`, `DeletedCtors`, and the `ITANIUM` forward-decl expectation.
