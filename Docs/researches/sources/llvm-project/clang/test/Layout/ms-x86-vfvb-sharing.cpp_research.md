# Research: sources/llvm-project/clang/test/Layout/ms-x86-vfvb-sharing.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-vfvb-sharing.cpp`
Purpose: regression suite for sharing or separating vftable/vbtable-bearing prefixes when combining ordinary bases, virtual bases, and aligned members. `A`..`D` deliberately vary whether the base contributes a vftable (`B2`, `B4`) or only a vbtable (`B3`), and whether the derived class can reuse that base as a primary layout anchor. Integration role: this covers a narrower but important MS ABI rule: when a derived object can share a control-pointer prefix with a base versus needing a fresh one; risk is subtle offset drift in seemingly similar inheritance graphs.
