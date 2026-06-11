# Research: sources/llvm-project/clang/test/SemaOpenACC/parallel-loc-and-stmt.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/parallel-loc-and-stmt.cpp`
C++ version of the compute-construct placement tests. It rejects file-scope and class-scope misuse, allows constructs on blocks/loops in functions and templates, and highlights a FIXME area where a construct before a declaration is currently tolerated/parsed differently than in C. The file helps track parser behavior differences between languages and documents intentional gaps.
