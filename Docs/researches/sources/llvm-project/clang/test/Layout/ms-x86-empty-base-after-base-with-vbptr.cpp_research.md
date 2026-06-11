# Research: sources/llvm-project/clang/test/Layout/ms-x86-empty-base-after-base-with-vbptr.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-empty-base-after-base-with-vbptr.cpp`
Purpose: regression test for placing empty nonvirtual bases after a base subobject that already contains a vbptr, without accidentally overlapping or misordering them. The type graph (`X`, `Y`, `Z`, then `A`..`G`) varies presence of ordinary non-empty bases (`U`), repeated virtual base type `V`, and multiple vbptr-carrying bases. Integration role: this narrows in on empty-base placement after MS virtual-inheritance control data; risk is aliasing distinct bases or shifting the virtual base boundary.
