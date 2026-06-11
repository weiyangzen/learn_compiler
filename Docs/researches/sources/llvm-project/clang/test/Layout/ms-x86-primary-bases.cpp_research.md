# Research: sources/llvm-project/clang/test/Layout/ms-x86-primary-bases.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-primary-bases.cpp`
Purpose: verifies MS primary-base selection across virtual inheritance, polymorphic vs non-polymorphic bases, and classes that mix vftable/vbtable responsibilities. Important types are `A`..`F` and `AX`..`FX`; the checks show when a base becomes primary, when the derived class must add its own vftable, and when vtordisp appears for a virtual polymorphic base. Integration role: this is central ABI coverage because primary-base choice changes object prefix layout and vtable sharing; risk is widespread binary breakage if selection logic regresses.
