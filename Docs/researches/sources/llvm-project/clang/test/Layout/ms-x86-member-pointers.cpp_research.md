# Research: sources/llvm-project/clang/test/Layout/ms-x86-member-pointers.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-member-pointers.cpp`
Purpose: verifies MS member-pointer and member-function-pointer sizes/alignments for forward-declared classes with different inheritance models (`__single_inheritance`, `__multiple_inheritance`, `__virtual_inheritance`, unknown `U`). The record types `SD`..`UF` show data-member pointers vs function-member pointers, and the expected layouts encode the ABI width expansion from single to multiple to virtual/unknown cases. Integration role: this is directly ABI-relevant beyond record layout because member-pointer representations are binary calling/serialization artifacts; risk is incorrect width/alignment for unresolved or virtual-inheritance classes.
