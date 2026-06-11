# Research: sources/llvm-project/clang/test/Layout/ms-x86-vfvb-alignment.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-vfvb-alignment.cpp`
Purpose: tests how virtual-function-bearing classes and virtual bases interact with strong alignment requirements, including aligned bases `B3`, virtual aligned bases via `B4`, and derived types that mix polymorphism with vbtables. Important types are `A`, `B`, `C`, `D`, `E`, `F`, `G/H`, `I/J`, `L/M`; checks pin exact positions of vftables, vbtable pointers, vtordisps, and aligned data members. Integration role: this guards the combined layout path where vftable/vbtable sharing and alignment both influence primary-prefix size; risk is incorrect reuse of space before aligned virtual bases.
