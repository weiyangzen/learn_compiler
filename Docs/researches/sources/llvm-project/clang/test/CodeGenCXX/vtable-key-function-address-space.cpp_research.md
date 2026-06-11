# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-address-space.cpp`
Purpose: regression coverage for key-function-triggered vtable emission on AMDGPU address-space targets, including template specialization/instantiation cases. Important symbols are `PR5697::A` with inline `f` and emitted constructors, plus `Base<T>`, `Derived<T>`, and specialized `Derived<char>::anchor`. Dependencies are Itanium key-function rules, template instantiation codegen, and nonzero vtable address spaces. Study note: this is mostly “must not assert” coverage around when the first emitted ctor forces vtable definition.
