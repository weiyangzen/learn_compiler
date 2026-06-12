# Research: sources/linux/arch/riscv/kernel/vdso/vgettimeofday.c

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/vgettimeofday.c`. Copied from arch/arm64/kernel/vdso/vgettimeofday.c

## Important APIs/Data Structures
Top-level routines include `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_clock_getres`.

## Control Flow
Top-level flow is organized around `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_clock_getres`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/time.h>`, `<linux/types.h>`, `<vdso/gettime.h>`.

## Integration Points
Within the allowed subset, `__vdso_clock_gettime` is referenced by `vdso.lds.S`; `__vdso_gettimeofday` is referenced by `vdso.lds.S`; `__vdso_clock_getres` is referenced by `vdso.lds.S`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.
