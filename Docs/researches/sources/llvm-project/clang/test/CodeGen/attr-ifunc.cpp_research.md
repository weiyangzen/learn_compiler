# Research: sources/llvm-project/clang/test/CodeGen/attr-ifunc.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-ifunc.cpp`
Purpose: C++-specific `ifunc` diagnostics, especially that resolver references must use mangled names and that fix-it hints suggest those names. Symbols `f1_ifunc`, `f6_resolver_resolver`, `f6_resolver`, and `func` are paired with `CHECK` lines validating parseable fix-its. Integration is with Clang diagnostics rather than IR structure; study note is that the test is mostly about frontend symbol resolution in the presence of C++ mangling.
