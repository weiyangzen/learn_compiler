# Research: sources/llvm-project/clang/test/Parser/cxx-template-recovery.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-template-recovery.cpp`
- Purpose: ensures recovery from an out-of-class member template definition naming undeclared `Foo`.
- Key items: `void Foo<T>::Bar(void*)`, namespace `baz`, subsequent valid declarations.
- Role / risks / notes: verifies one bad template definition does not break later namespace-qualified declarations.
