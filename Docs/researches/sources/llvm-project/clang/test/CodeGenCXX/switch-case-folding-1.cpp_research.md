# Research: sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-1.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-1.cpp`
Crash-only regression for constant-folded switch/case handling with nested `do`/`switch` and a case label embedded in a block. There are no IR assertions beyond successful compilation, so its value is parser/CFG-to-CodeGen robustness.
