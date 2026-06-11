# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_unpkx4.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_unpkx4.c`
Purpose: same widening-unpack coverage as `unpkx2`, but for `x4` tuple outputs fed from `x2` tuple inputs.

Important symbols/config:
- Same macro pattern and feature setup as `unpkx2`.
- Functions accept tuple inputs such as `svint8x2_t` and return wider tuples like `svint16x4_t`.
- IR checks use `@llvm.aarch64.sve.{s,u}unpk.x4.*`.

Dependencies/integration role:
- Focuses on tuple-to-tuple widening ABI, which is a different shape from the scalar-vector `x2` file.
- Validates both signed and unsigned widening across 8/16/32-bit source families.

Risks/study notes:
- This file is mostly about tuple coercion count and element-width selection.
- As with `unpkx2`, negative diagnostics and lane/immediate constraints are not covered.
