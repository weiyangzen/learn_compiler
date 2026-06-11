# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-move-assignment.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-move-assignment.cpp`
The move-assignment analogue of the previous file: abstract base `B` declares pure virtual `operator=(D&&)`, and derived `D` must get an implicit virtual move-assignment definition referenced by its vtable. Study note: it confirms synthesis for special members beyond destructors.
