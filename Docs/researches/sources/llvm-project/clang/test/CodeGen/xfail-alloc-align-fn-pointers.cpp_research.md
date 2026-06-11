# Research: sources/llvm-project/clang/test/CodeGen/xfail-alloc-align-fn-pointers.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xfail-alloc-align-fn-pointers.cpp`
Explicit XFAIL reproducer for crashes around `alloc_align` applied to function-pointer and member-function-pointer types. It has no behavioral assertions beyond “currently crashes”; study note is that the unsupported attribute placement is the real regression surface.
