# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/f16-getset.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/f16-getset.c`
- Purpose: half-precision NEON get/set/dup tests, again covering both LLVM and CIR paths.
- Configuration: requires `+neon +fullfp16` and disables lax vector conversions; RUN lines check direct LLVM, LLVM-from-CIR, and CIR.
- Important symbols: `test_vdup*_f16`, `test_vduph_*`, and related lane/high-low helpers; expected lowering uses `insertelement`, `extractelement`, and `shufflevector`.
- Dependencies: `<arm_neon.h>`, full FP16 support, and ClangIR infrastructure.
- Integration role: acts as the FP16 analogue of the BF16 get/set file, proving consistent lowering for scalar splats, lane duplication, and scalar extraction.
- Risks: moderate brittleness from exact shuffle masks and CIR textual forms, but much simpler than the larger arithmetic files.
- Study notes: compare directly with `bf16-getset.c`; the structure is nearly parallel, which makes differences in type support and lowering easier to isolate.
