# Research: sources/llvm-project/llvm/include/llvm/TableGen/AArch64ImmCheck.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/AArch64ImmCheck.h`
Tiny value object used by TableGen-side AArch64 intrinsic immediate-range checking. Important fields are immediate argument index, check kind, element size, and vector size; API is just constructor/copy/defaulted destructor plus getters. Integration role is schema/config transport rather than logic; risk is low, but `Kind` is an opaque unsigned here, so meaning lives outside this header.
