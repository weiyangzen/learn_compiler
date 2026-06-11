# Research: sources/llvm-project/clang/test/CodeGenCXX/block-byref.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/block-byref.cpp`
Minimal regression that a C++ reference captured by a block still mutates the original global. `test()` binds `int &a = b` and creates a block assigning `2`; checks only require the block invoke function to store into `@b`. Its role is ensuring reference capture lowering aliases the referent, not a copied temporary; low complexity but ABI-sensitive to block capture layout.
