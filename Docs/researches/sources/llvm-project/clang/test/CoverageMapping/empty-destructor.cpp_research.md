# Research: sources/llvm-project/clang/test/CoverageMapping/empty-destructor.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/empty-destructor.cpp`
- Purpose: Regression test for coverage mapping involving destruction of a local object with virtual destructor.
- Important symbols/config: `struct A { virtual ~A(); };` and `PR32761()` instantiating `A a;`.
- Dependencies/integration/risk: Ensures implicit destructor code paths do not break function coverage layout.
