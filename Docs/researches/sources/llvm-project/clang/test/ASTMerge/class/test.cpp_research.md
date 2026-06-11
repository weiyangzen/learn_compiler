# Research: sources/llvm-project/clang/test/ASTMerge/class/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class/test.cpp`
Merge harness expecting four warnings: `B` layout mismatch, enum `E` mismatch, and two friend-set mismatches. It also runs a `-Wno-odr -Werror` line, so a study note is that warning suppression is part of the contract, not just detection.
