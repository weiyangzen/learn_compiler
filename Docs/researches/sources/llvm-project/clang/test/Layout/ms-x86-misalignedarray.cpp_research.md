# Research: sources/llvm-project/clang/test/Layout/ms-x86-misalignedarray.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-misalignedarray.cpp`
Purpose: checks that arrays of a virtual-inheritance type diagnose on ILP32 and still dump expected layout on x64. `T2` is a virtually-derived element type and `T3` embeds `T2 a[1]`; the `#ifdef _ILP32` expected-error asserts the frontend rejects misaligned array elements where necessary. Integration role: this is a semantic-plus-layout guard for array element suitability under MS object model rules; risk is allowing arrays of layout-unstable elements on 32-bit targets.
