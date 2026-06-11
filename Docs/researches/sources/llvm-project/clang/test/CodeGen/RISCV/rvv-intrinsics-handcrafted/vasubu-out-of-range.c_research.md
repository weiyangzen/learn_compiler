# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vasubu-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vasubu-out-of-range.c`
Purpose: unsigned version of `vasub-out-of-range.c`, ensuring invalid immediates are rejected for averaging unsigned subtract intrinsics. The structure mirrors the signed variant.

Important symbols/configuration: `__riscv_vasubu_*_u32m1*` is called with illegal immediate `5`, expecting `[0, 3]`. Types are `vuint32m1_t` and `vbool32_t`.

Dependencies/integration role: validates consistency of semantic checking across signed/unsigned siblings. In a generated intrinsic system, this helps catch missing attribute propagation on one family.

Risks/study notes: the file’s value is mostly combinatorial coverage. If reviewing builtin tables, compare it directly with `vasub` for parity.
