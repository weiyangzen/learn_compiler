# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte64.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte64.c`
- Purpose: Same load-entry coverage for 64-bit base element size.
- Important symbols/config: Covers `double*`, `int64_t*`, `uint64_t*`; all map to `llvm.riscv.sf.vlte64.i64`.
- Dependencies/integration: Again depends on `+xsfmmbase`; floating-point feature flags are not requested here despite `double*`, so the builtin interface itself appears width-driven at CodeGen level.
- Risks/study notes: Worth noting the absence of explicit `+zve64d` in this file; the test only asserts intrinsic emission, not vector floating-point computation.
