# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/virtual-base-cast.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/virtual-base-cast.cpp`
Purpose: verifies pointer adjustment for casts from a most-derived object with virtual bases to various base subobjects, including additional fixed offsets layered on top of vbase offsets. Important symbols are global pointers `x` and `y`, vptr loads, negative offsets into the vtable (`-32`, `-40`, `-48`), and the extra `+16` adjustment for `BB*`; dependencies are Itanium virtual inheritance layout and null-preserving cast rules in classic codegen. Integration role: checks CIR’s direct ABI-level pointer arithmetic for virtual base conversion; risk/study note: CIR appears to omit the explicit null branch present in `OGCG`, so the study focus is on whether null preservation is handled elsewhere or intentionally normalized.
