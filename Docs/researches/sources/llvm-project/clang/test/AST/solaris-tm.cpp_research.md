# Research: sources/llvm-project/clang/test/AST/solaris-tm.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/solaris-tm.cpp`
ABI/mangling regression for Solaris-specific treatment of `std::tm` and `std::ldiv_t` declared in `extern "C"` inside `namespace std`. LLVM IR symbol names are FileChecked for Solaris vs Linux triples, so the integration role is frontend ABI naming correctness rather than AST shape.
