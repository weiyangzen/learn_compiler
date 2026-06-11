# Research: sources/llvm-project/clang/test/CodeGen/mms-bitfields.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mms-bitfields.c`
Purpose: tests Microsoft-compatible layout and initializer packing for normal fields plus packed bitfields. Key items are `s1`-`s3`, `Inner`, `HEADER`, and globals `variable`/`hdr`; config uses `-fms-layout-compatibility=microsoft` and `#pragma pack(1)`. Integration role is record layout and constant-emission correctness; risk is wrong padding/bit offsets across packed unions and anonymous bitfield gaps.
