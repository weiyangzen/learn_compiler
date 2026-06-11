# Research: sources/llvm-project/clang/test/SemaTemplate/lookup-dependent-bases.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/lookup-dependent-bases.cpp`
MS-compatibility regression for unqualified lookup into dependent bases, including nested classes. Symbols are `A<T>::D`, `B : A<T>`, and nested/base combinations in `nested_nodep_base` / `nested_dep_base`; dependency is `-fms-compatibility`. Integration role is verifying Microsoft-extension lookup warnings and accepted/rejected edge cases, especially for inner classes with dependent bases.
