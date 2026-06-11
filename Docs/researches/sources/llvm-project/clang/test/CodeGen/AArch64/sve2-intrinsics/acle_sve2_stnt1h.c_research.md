# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1h.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1h.c`
- Purpose: Halfword non-temporal scatter-store tests, analogous to `stnt1b.c` but truncating to `i16`.
- Important symbols/config: Emits `trunc` to halfword vectors; `_index` scalar forms scale by `1` byte shift (`shl i64 index, 1`); both signed and unsigned payload/vector-pointer combinations are checked.
- Dependencies: `arm_sve.h`, `+sve2`, LLVM `stnt1` halfword scatter intrinsics, `convert.from.svbool`.
- Integration role: Confirms the frontend performs width narrowing and addressing-mode selection correctly for 16-bit non-temporal stores.
- Risks: Like the other scatter-store tests, it is highly coupled to current IR spelling; equivalent lowering refactors could force bulk regeneration.
- Study notes: The `shl` factor in `_index` cases is the clearest cue that ACLE “index” means element index, not byte offset.
