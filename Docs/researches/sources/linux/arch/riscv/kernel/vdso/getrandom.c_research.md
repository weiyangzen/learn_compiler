# Research: sources/linux/arch/riscv/kernel/vdso/getrandom.c

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/getrandom.c`, centered on `__vdso_getrandom` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `__vdso_getrandom`.

## Control Flow
Top-level flow is organized around `__vdso_getrandom`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/types.h>`.

## Integration Points
Within the allowed subset, `__vdso_getrandom` is referenced by `vdso.lds.S`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.
