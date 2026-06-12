# Research: sources/linux/arch/riscv/kernel/vdso/hwprobe.c

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/hwprobe.c`. Defer to the syscall for exotic requests. The vdso has answers stashed away only for the "all cpus" case. If all CPUs are homogeneous, then this function can handle requests for arbitrary

## Important APIs/Data Structures
Top-level routines include `riscv_vdso_get_values`, `riscv_vdso_get_cpus`, `__vdso_riscv_hwprobe`. Important type declarations include `struct riscv_hwprobe *p = pairs;`; `struct riscv_hwprobe *end = pairs + pair_count;`; `struct riscv_hwprobe *p = pairs;`; `struct riscv_hwprobe *end = pairs + pair_count;`; `struct riscv_hwprobe t = {`.

## Control Flow
Top-level flow is organized around `riscv_vdso_get_values`, `riscv_vdso_get_cpus`, `__vdso_riscv_hwprobe`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/string.h>`, `<linux/types.h>`, `<vdso/datapage.h>`, `<vdso/helpers.h>`.

## Integration Points
Within the allowed subset, `__vdso_riscv_hwprobe` is referenced by `vdso.lds.S`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.
