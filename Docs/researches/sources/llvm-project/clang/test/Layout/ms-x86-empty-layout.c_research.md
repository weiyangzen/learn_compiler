# Research: sources/llvm-project/clang/test/Layout/ms-x86-empty-layout.c

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-empty-layout.c`
Purpose: C-mode test for size/alignment of zero-length array members under MS layout, including explicit field alignment and packing. The cases compare plain `int[0]`/`long long[0]`, field-level `__declspec(align(...))`, and packed structs with explicit outer alignment, verifying how empty layout still rounds size. Integration role: this covers MSVC-compatible flexible-zero-member behavior in C; study note is that x86 uses surprising `sizeof=4` in some empty-long-long cases despite `align=8`, which is exactly the behavior being pinned.
