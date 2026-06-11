# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_state_builtin.c

Source group: `group-005114-6ce2ed13816e`
Grouped report: `Docs/researches/groups/group-005114-6ce2ed13816e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_state_builtin.c`
- Purpose: compile-only ABI/type test for the SME state builtin.
- Important symbols/configuration: `test_sme_state_builtin(uint64_t *a, uint64_t *b) __arm_streaming_compatible` calls `__builtin_arm_get_sme_state(a, b)`.
- Dependencies: only `<stdint.h>`; RUN lines cover `aarch64-linux`, `aarch64-windows`, and `aarch64-darwin`.
- Integration role: guards the builtin signature against target-dependent `unsigned long` sizing differences, specifically LP64 vs LLP64.
- Study notes: there is no FileCheck because the point is successful semantic typing across triples, not a specific IR pattern.
- Risks: very narrow coverage. It verifies declaration shape, not returned data layout or lowering details.
