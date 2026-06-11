# Research: sources/llvm-project/clang/test/CodeGenCXX/static-mutable.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-mutable.cpp`
Checks that a `static const S` with a `mutable` field is emitted as a mutable global rather than a constant. The code is tiny, but it protects against const-propagation mistakes that would make `++s.n` invalid at IR level.
