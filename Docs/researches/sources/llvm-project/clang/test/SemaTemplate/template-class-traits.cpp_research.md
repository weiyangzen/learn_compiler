# Research: sources/llvm-project/clang/test/SemaTemplate/template-class-traits.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-class-traits.cpp`
Purpose: checks `__is_polymorphic` on a class template inheriting a virtual base-like type. Important symbols are `HasVirt` and `InheritPolymorph<T>`; integration is a single compile-time array assertion. Study note: this is builtin trait coverage rather than user-visible template semantics.
