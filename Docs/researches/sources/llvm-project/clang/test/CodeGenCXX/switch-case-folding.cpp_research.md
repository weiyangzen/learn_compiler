# Research: sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding.cpp`
Another crash regression for constant-folded nested switch/do-case structure, this time with a compile-time `switch (4)`. It overlaps with `switch-case-folding-1.cpp` but fixes the selector at compile time.
