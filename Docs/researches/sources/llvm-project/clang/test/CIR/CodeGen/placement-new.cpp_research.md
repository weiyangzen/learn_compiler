# Research: sources/llvm-project/clang/test/CIR/CodeGen/placement-new.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/placement-new.cpp`
Purpose: proves reserved placement `new (p) A()` lowers to direct construction at the supplied address rather than an allocating call. Important symbols are the reserved placement `operator new(size_t, void*)`, `A`, the bitcast from `void*` to `A*`, and the direct constructor call `_ZN1AC1Ev`. Integration role: this isolates C++ front-end/CIR behavior for placement-new syntax in the simplest reserved-operator case. Risks/study notes: the test is intentionally narrow; any future change that reintroduces an allocation call or mishandles the cast would violate C++ placement-new semantics.
