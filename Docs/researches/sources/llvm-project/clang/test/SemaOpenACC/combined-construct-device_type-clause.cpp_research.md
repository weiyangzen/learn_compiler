# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-clause.cpp`
Purpose: C++ `-verify` test for `device_type`/`dtype` on combined constructs, mainly checking template-dependent parsing. Important symbols/config: `TemplUses<T>`, valid simple device names, and one invalid dependent expression `device_type(T::value)` with instantiation triggered by `Inst()`. Dependencies/integration: exercises parser recovery and template diagnostics when a clause expects identifiers rather than arbitrary C++ expressions. Risks/study notes: compact but targeted; the key behavior is that dependent qualified names are still rejected syntactically, not deferred as valid device selectors.
