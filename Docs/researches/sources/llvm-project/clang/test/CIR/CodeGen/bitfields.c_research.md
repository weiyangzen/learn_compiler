# Research: sources/llvm-project/clang/test/CIR/CodeGen/bitfields.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields.c`
- Purpose: main C bitfield coverage file for layout, signed/unsigned extraction, stores, volatile accesses, unary/binop updates, and aggregate shapes.
- Important symbols/config: record-layout checks for `A`, `D`, `S`, `T`, `U`, `Clip`; accessors `load_field`, `load_field_unsigned`; mutators `store_field`, `store_bitfield_to_bitfield`, `get_volatile`, `set_volatile`, `unOp`, `binOp`; many `#bfi_*` metadata references.
- Dependencies/integration: validates CIR `get_member`, `get_bitfield`, `set_bitfield` against LLVM shift/mask/trunc/zext/sext patterns and volatile load/store emission. Also covers packed/padded record layout in CIR vs LLVM structural types.
- Risks/study notes: this is the central study file for CIR bitfield semantics. Volatile bitfields and read-modify-write updates are the most regression-prone paths because they combine layout, sign extension, masking, and memory ordering rules.
