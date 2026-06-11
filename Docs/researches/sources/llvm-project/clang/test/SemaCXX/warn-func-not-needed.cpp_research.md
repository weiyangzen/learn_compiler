# Research: sources/llvm-project/clang/test/SemaCXX/warn-func-not-needed.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-func-not-needed.cpp`
Purpose: tests `-Wall` emission of “function is not needed and will not be emitted” for unused internal-linkage functions and specializations. It covers namespace-scope statics, template specializations, deferred references through templates, and name shadowing of local declarations; integration role is dead-definition emission analysis in Sema/CodeGen handoff, with risk around whether template instantiation counts as a real use.
