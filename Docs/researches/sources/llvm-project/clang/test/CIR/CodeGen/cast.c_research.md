# Research: sources/llvm-project/clang/test/CIR/CodeGen/cast.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cast.c`
- Purpose: C cast coverage for union functional-style casts and GCC assign-from-cast extension.
- Important symbols/config: `union Union`, `toUnion`, `toUnionAssign`, external `getF`.
- Dependencies/integration: shows CIR bitcasting function pointers to exact call signatures, storing scalar payloads into union storage via pointer bitcast, and returning unions by value.
- Risks/study notes: `toUnionAssign` is the ABI-interesting part because it materializes union storage then writes through an integer-typed view.
