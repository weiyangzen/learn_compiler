# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/bmi2intrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/bmi2intrin.h`
Purpose: PowerPC emulation layer for x86 BMI2 GPR intrinsics. Important symbols are `_bzhi_u32/_u64`, `_mulx_u32/_u64`, and on `__PPC64__` plus `_ARCH_PWR7`, `_pdep_u64/_u32` and `_pext_u64/_u32`; implementations use scalar shifts, `unsigned __int128`, popcount/clz builtins, and sometimes `__builtin_bpermd` for optimized constant-mask extraction. Integration role is via `x86gprintrin.h` to let PPC builds compile x86-bitmanip-heavy code. Risks/study notes: several shift formulas can hit edge cases if the mask/count semantics exceed width, and the file is explicitly approximation/porting support rather than ISA-faithful microarchitectural behavior.
