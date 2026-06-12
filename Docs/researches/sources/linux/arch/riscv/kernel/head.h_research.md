# Research: sources/linux/arch/riscv/kernel/head.h

## Purpose
Declares shared early-boot symbols used between RISC-V boot assembly and C code.

## Important APIs/Data Structures
- Declares `extern atomic_t hart_lottery`.
- Declares `asmlinkage void __init setup_vm(uintptr_t dtb_pa)`.
- Under `CONFIG_RISCV_BOOT_SPINWAIT`, declares `__cpu_spinwait_stack_pointer[]` and `__cpu_spinwait_task_pointer[]`.

## Control Flow
No runtime behavior exists here; the header makes early boot state and setup entry points visible across translation units.

## Dependencies
Depends on generic linkage/init headers and on matching symbol definitions in `head.S` and `cpu_ops_spinwait.c`.

## Integration Points
Ties the early VM setup C path to boot assembly and exposes the spinwait shared arrays used for secondary hart release.

## Risks
- Declaration drift here would break boot-time symbol linkage in subtle ways because consumers are low-level assembly and early init code.

## Test/Build Signals
- `CONFIG_RISCV_BOOT_SPINWAIT` is the key API-shape signal.
