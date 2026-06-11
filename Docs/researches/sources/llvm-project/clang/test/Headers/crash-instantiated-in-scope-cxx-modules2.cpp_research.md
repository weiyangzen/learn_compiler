# Research: sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules2.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules2.cpp`
- Purpose: Reproducer for module/header-unit crashes involving lambdas inside inline destructor/member definitions.
- Notes: `A::~A()` and `B::g()` both instantiate nested lambdas through template `f`; study focus is that local lambda declarations survive header-unit serialization.
