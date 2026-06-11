# Research: sources/llvm-project/clang/test/Layout/aix-packed-bitfields.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-packed-bitfields.c`
Purpose: AIX packed-bitfield test suite covering default layout, `#pragma align(packed)`, `#pragma pack(1/2)`, and `packed` attributes with zero-width bitfields. Important symbols: `A`, `AlignPacked`, `Pack1`, `Pack2`, `PackedAttr`, `PackedAttrAndPragma`. Integration: validates compressed bitfield packing rules on 32/64-bit AIX. Risks/study: study how zero-width bitfields still force alignment even under packed forms.
