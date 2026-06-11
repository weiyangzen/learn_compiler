# Research: sources/llvm-project/clang/test/DebugInfo/CXX/2010-05-12-PtrToMember.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-05-12-PtrToMember.cpp`
Purpose: minimal check that pointer-to-member locals are emitted in debug info. Key symbols are `Foo`, global `foo`, local `int Foo::* pmi = &Foo::y;`, and the `DILocalVariable` presence check. Integration is local variable typing for member pointers.
