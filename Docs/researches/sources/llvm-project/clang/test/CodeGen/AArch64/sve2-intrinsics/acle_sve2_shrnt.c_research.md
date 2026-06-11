# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnt.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shrnt.c`
- Purpose: Verifies `svshrnt*_n_*` lowering, where a narrowed shifted result is inserted into the top half of an existing destination vector.
- Important symbols/config: Each test takes `op` plus wide `op1`; FileCheck expects three-operand IR `llvm.aarch64.sve.shrnt.*(dest, src, imm)`.
- Dependencies: `arm_sve.h`, Clang SVE2 lowering, LLVM `shrnt` intrinsics, `FileCheck`.
- Integration role: Ensures frontend preserves the extra accumulator/destination operand that distinguishes `shrnt` from `shrnb`.
- Risks: Structural checks only; does not verify which lanes are preserved/overwritten beyond selecting the `shrnt` intrinsic.
- Study notes: The signature shape is the key thing to remember: narrow destination type first, then wide source, then immediate.
