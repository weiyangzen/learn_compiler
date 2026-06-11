# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-consteval.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-consteval.cpp`
Purpose: large consteval lowering suite covering immediate function non-emission, constant folding into locals/globals, references/pointers/rvalue refs, aggregates, constructors, user conversions, virtual bases, void immediate calls, and several regressions. Important symbols span `ret7`, `retI`, `retAgg`, `AggCtor`, `UserConv`, `virt::c`, `GH82154`, `GH93040`, with `EVAL` vs `EXPR` modes comparing true consteval against `#define consteval ""`. Study note: this is the main reference file for how Clang erases immediate calls from IR while still materializing their results correctly.
