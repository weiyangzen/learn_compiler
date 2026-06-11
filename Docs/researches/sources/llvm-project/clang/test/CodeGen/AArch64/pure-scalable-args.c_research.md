# Research: sources/llvm-project/clang/test/CodeGen/AArch64/pure-scalable-args.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/pure-scalable-args.c`
- Purpose: ABI/codegen test for AArch64 pure scalable types (PSTs) under SVE/SVE2.1, contrasting AAPCS vs Darwin PCS for argument passing, returns, variadics, and `va_arg`.
- Important symbols: fixed-size SVE typedefs via `arm_sve_vector_bits(128)`; aggregates `PST`, `SmallPST`, `BigPST`, `HFA`, `HVA`, `SmallAgg`; many `test_*` functions probe register exhaustion, tuple interaction, indirect passing, and callee-side reconstruction.
- Dependencies/integration: uses `<arm_neon.h>`, `<arm_sve.h>`, `<stdarg.h>`; `RUN:` lines compile for Linux and Apple AArch64 with `-mvscale-min/max=1`; `FileCheck` matches exact LLVM IR shapes, intrinsic insert/extract ops, and ABI-lowered function signatures.
- Risks/study notes: highly ABI-fragile by design; useful study points are PST register decomposition into Z/P registers, Darwin’s more-indirect lowering, variadic PST handling via pointers/memcpy, and `va_arg` consuming pointer-sized slots for indirectly-passed composites.
