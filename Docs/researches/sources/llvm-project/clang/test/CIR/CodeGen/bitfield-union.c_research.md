# Research: sources/llvm-project/clang/test/CIR/CodeGen/bitfield-union.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfield-union.c`
- Purpose: exercises union layout and union bitfield store lowering.
- Important symbols/config: unions `demo` and `zero_bit`; globals `d`, `z`; function `f`; CIR record types plus `#cir.bitfield_info` for `y` and `z`.
- Dependencies/integration: checks CIR member access to union fields and lowering of `cir.set_bitfield` to byte-level masking/or in LLVM. Also confirms zero-width bitfield in a union does not change overall LLVM storage type here (`{ i32 }`).
- Risks/study notes: union bitfields are sensitive to storage type and offset computation. This file is concise evidence that CIR models bitfield storage separately from the nominal field types.
