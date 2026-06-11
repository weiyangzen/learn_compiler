# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/bmiintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/bmiintrin.h`
Purpose: PowerPC implementation of x86 BMI1 scalar intrinsics. It defines `_tzcnt_*`, `_bextr_*`, `_blsi_*`, `_blsmsk_*`, `_blsr_*`, and `__andn_*` using scalar arithmetic and `__builtin_ctz/ctzll`; 64-bit variants exist only on `__PPC64__`. Integration role is the lower layer included by PPC `x86gprintrin.h`. Risks/study notes: `tzcnt` wrappers call `ctz` directly, so zero-input behavior follows builtin/UB rules rather than a separately guarded architectural contract; `_bextr_*` is also shift-sensitive on extreme position/length values.
