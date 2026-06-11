# Research: sources/llvm-project/clang/test/Layout/ms-x86-empty-nonvirtual-bases.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-empty-nonvirtual-bases.cpp`
Purpose: stresses ordinary empty-base layout with aligned empty bases, repeated empty bases, mixed empty/non-empty members, and zero-length-array bases. Important symbols are aligned empties `B0`..`B4`, data bases `C0`..`C4`, and derived cases `A`..`J` that show how empty bases consume or reuse address space depending on ordering and alignment. Integration role: this protects the nonvirtual empty-base optimizer in MS mode; risk is especially high around aligned empties where `sizeof`, `nvsize`, and member offsets diverge.
