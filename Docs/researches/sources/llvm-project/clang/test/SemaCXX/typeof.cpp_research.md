# Research: sources/llvm-project/clang/test/SemaCXX/typeof.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typeof.cpp`
Very small parser/Sema test for GNU `typeof` variants in C++. It distinguishes invalid bare `typeof_unqual(int) u = 12;` from supported GNU spellings `__typeof_unqual` and `__typeof_unqual__`, and includes a template case (`GH97646`) ensuring `__typeof__(B)` works for a dependent boolean non-type template parameter. Integration role is extension spelling support and parser recovery around similar-looking tokens. Risk is mainly keyword parsing and extension-compatibility regressions.
