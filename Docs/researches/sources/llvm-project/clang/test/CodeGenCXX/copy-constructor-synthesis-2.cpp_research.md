# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis-2.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis-2.cpp`
Synthesized copy ctor/assignment for union `PR23373` should use `memcpy`, while a polymorphic `A` copy ctor must reestablish its vptr before copying the rest. Important symbols are `pr23373_a/b`, `pr23373_f/g`, and `A x(A&)`; the risk is union special-member lowering or missing vptr initialization.
