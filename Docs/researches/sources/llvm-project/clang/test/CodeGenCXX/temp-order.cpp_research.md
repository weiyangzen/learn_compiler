# Research: sources/llvm-project/clang/test/CodeGenCXX/temp-order.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/temp-order.cpp`
Runtime-style regression encoded as arithmetic on destructor side effects to prove temporary destruction order across `if`, `while`, `for`, comma, and short-circuit operators. `TempTracker`, `A`, `f0`-`f8`, and the `ORDER*` macros are the core mechanism. This is valuable when reasoning about sequencing guarantees and copy-elision side effects under optimization.
