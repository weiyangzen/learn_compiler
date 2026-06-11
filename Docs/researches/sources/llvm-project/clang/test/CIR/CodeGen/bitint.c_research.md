# Research: sources/llvm-project/clang/test/CIR/CodeGen/bitint.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/bitint.c`
- Purpose: validates `_BitInt` type representation, alignment, globals, and calling convention distinctions from ordinary integers like `__int128`.
- Important symbols/config: CIR aliases such as `!s32i_bitint`, `!s128i_bitint`, `!s256i_bitint`; globals `bitint128_var`, `int128_var`, `bitint254_var`, `bitint257_var`; functions taking 32/128/254/257-bit values.
- Dependencies/integration: compares CIR type spelling with LLVM IR choices and legacy ABI lowering, especially by-value vs byval-pointer passing for large odd-width integers in OGCG.
- Risks/study notes: ABI behavior is the key topic. The file shows a visible divergence: CIR/LLVM pipeline can represent `i254/i257` directly, while OGCG falls back to padded/byval forms for some widths.
