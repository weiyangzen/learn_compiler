# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512copy-builtins.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512copy-builtins.c`
- Purpose: narrow CodeGen test for AVX10.2 “copy/move” style vector intrinsics.
- Configuration: single `RUN:` uses `+avx10.2`, `x86_64-unknown-unknown`, pedantic warnings, and disables the GNU statement-expression warning.
- Important symbols: `test_mm_move_epi32` and `test_mm_move_epi16`, exercising `_mm_move_epi32` and `_mm_move_epi16`.
- Dependencies: `<immintrin.h>` and `<stddef.h>`; no helper header or constexpr checks here.
- Integration role: confirms these intrinsics lower to pure `shufflevector` IR with the expected lane-selection masks, rather than custom target intrinsics.
- Risks: very small surface area, but highly sensitive to lane order conventions; any header-side semantic change would immediately change the shuffle masks.
- Study notes: this file is useful as a “header builtin expansion” example rather than a target-intrinsic example; the checks show exactly which lanes are kept and which become copied-from-upper/poison positions.
