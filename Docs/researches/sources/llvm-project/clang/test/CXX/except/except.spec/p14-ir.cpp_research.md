# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p14-ir.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p14-ir.cpp`
- LLVM IR test for implicit special members inheriting `nounwind` when their generated constructor paths are non-throwing. It covers copy constructors and default constructors across bases with differing exception specs.
- Symbols `X0`–`X9` drive emitted constructors, and `FileCheck` asserts `nounwind` calls plus absence of `__cxa_call_unexpected` for non-throwing cases. Integration is CodeGen rather than diagnostics; study focus is how semantic exception specs lower into IR attributes and EH paths.
