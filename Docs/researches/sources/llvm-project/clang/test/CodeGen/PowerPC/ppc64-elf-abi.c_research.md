# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-elf-abi.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-elf-abi.c`
Purpose: Tests front-end ABI selection differences between ELFv1 and ELFv2 for small homogeneous float aggregates.

Important symbols/configuration: `struct fab` and `func_fab`; runs cover ppc64 big-endian default/forced ELFv1/ELFv2 and ppc64le default/forced overrides.

Dependencies: ABI selection logic only.

Integration role: Confirms that ELFv1 uses sret plus coerced input, while ELFv2 returns/passes `[2 x float]` directly.

Risks: Small aggregate ABI classification is a common regression point during target default changes.

Study notes: This is a minimal, high-signal test for the practical user-visible difference between ELFv1 and ELFv2.
