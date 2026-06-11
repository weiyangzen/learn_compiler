# Research: sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-type-scope.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-type-scope.cpp`
Purpose: verifies typedef members of a template instantiation are scoped to the instantiated composite type. Key symbols are `Y<T>::outside`, member `o`, and global `Y<> y`. Integration is correct scope assignment after default template-arg substitution.
