# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtnb.c

Source group: `group-005153-a7704f76fd21`
Grouped report: `Docs/researches/groups/group-005153-a7704f76fd21_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qxtnb.c`
- Purpose: tests saturating narrow-bottom builtins `svqxtnb*` for signed and unsigned narrowing from 16/32/64-bit lanes to half-width results.
- Important symbols/config: standard `SVE_ACLE_FUNC` macro; `RUN:` lines require `+sve +sve2`; only unpredicated forms are present.
- Dependencies and lowering: checks map directly to `llvm.aarch64.sve.sqxtnb.*` and `uqxtnb.*` intrinsics with no predicate conversion or scalar splat logic.
- Integration role: verifies the simplest ACLE-to-IR path for SVE2 narrowing instructions, useful as a baseline against the more complex `qxtnt` and signed-to-unsigned variants.
- Risks: low semantic complexity, but exact result vector type is critical because these intrinsics change both element width and lane count.
- Study notes: “nb” means narrow into the bottom half of the destination vector; this file shows pure single-source narrowing without merge operands.
