# Research: sources/llvm-project/clang/test/CIR/CodeGen/cxx-rewritten-binary-operator.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-rewritten-binary-operator.cpp`
Tests C++20 rewritten `!=` generation from `operator==` by expecting a call to `HasOpEq::operator==` followed by `cir.not`. Integration-wise this is a semantic-lowering check rather than an ABI one, but the bool representation boundary (`!cir.bool` vs LLVM `i1`/stored `i8`) is the main detail to watch.
