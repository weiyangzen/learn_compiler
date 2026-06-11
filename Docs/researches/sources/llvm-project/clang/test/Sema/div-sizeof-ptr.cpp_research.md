# Research: sources/llvm-project/clang/test/Sema/div-sizeof-ptr.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/div-sizeof-ptr.cpp`
C++ warning test for `-Wsizeof-pointer-div`. `test` contrasts pointer cases like `sizeof(p)/sizeof(*p)` with legitimate array cases and non-count divisions; the run line uses `-verify` only, no codegen. Integration role is catching the classic pointer-size/count bug while avoiding false positives on real arrays or unrelated arithmetic.
