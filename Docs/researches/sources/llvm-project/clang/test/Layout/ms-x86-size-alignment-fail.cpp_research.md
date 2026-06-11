# Research: sources/llvm-project/clang/test/Layout/ms-x86-size-alignment-fail.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-size-alignment-fail.cpp`
Purpose: regression test for corner cases where MS size/alignment computation can underflow or mis-round, especially with virtual bases, explicit `align(1)`, and polymorphic objects. `A`..`F` are small probes that pin final `sizeof`, `align`, and `nvsize` when the nonvirtual prefix is smaller than the virtual-base tail or when vftable/vbtable consume most of the object. Integration role: this is a safety net around “minimum object size vs required alignment” logic; study note is that some names imply prior failures in size/alignment reconciliation rather than intended language features.
