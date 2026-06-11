# Research: sources/llvm-project/clang/test/Layout/ms-aligned-array.c

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-aligned-array.c`
Purpose: validates MS layout handling when alignment comes through array element types and typedef sugar, even inside `#pragma pack(push, 2)`. Important pieces are `AlignedStruct`, typedef `AlignedStruct2`, flexible/incomplete array cases in `B` and `C`, and `CHECK_SIZE` `_Static_assert`s that force semantic correctness alongside `-fdump-record-layouts`. Integration role: this covers Clang’s record-layout walker through arrays/typedefs under MS extensions; study note is the FIXME about other sugar like `_Atomic`, which marks a known coverage gap.
