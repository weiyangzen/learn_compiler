# Research: sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility-2.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility-2.cpp`
Purpose/role: ensures a template pattern loaded but not properly visible cannot be instantiated after an import merges in a matching declaration. Important symbols/configuration: synthetic modules `A1`, `A2`, `A3` each define `template<typename T> class A {}; template<typename T> inline bool f(const A<T>&) { return T::error; }`; TU loads `A3`, imports `A2`, then calls `f(o)` and expects “cannot be used prior to”. Dependencies/integration: local submodule visibility is enabled. Risks/study notes: distinguishes “same canonical entity” from “currently visible definition/pattern”.
