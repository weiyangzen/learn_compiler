# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-aggregates.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-aggregates.c`
Purpose: Broad ppc64le ABI test for homogeneous float aggregates, homogeneous vector aggregates, non-power-of-two vector aggregates, and small aggregate returns.

Important symbols/configuration: `func_f1`–`func_f9`, `func_v1`–`func_v9`, `func_v3f1`–`func_v3f9`, plus callers and small-return functions `ret_s1`–`ret_s17`.

Dependencies: Altivec enabled; uses `llvm.memcpy` for oversized cases.

Integration role: Encodes ELFv2 little-endian aggregate ABI rules: direct array-valued returns up to size/count limits, then sret/byval fallback.

Risks: Very broad surface area. Non-power-of-two vector aggregates (`float3`) are explicitly a Clang extension, so behavior here is implementation-defined but important.

Study notes: Good reference for PPC64LE homogeneous aggregate thresholds: up to 8 members direct, 9th member triggers sret. Small byte-array returns are scalar-packed through 16 bytes, then switch to sret at 17.
