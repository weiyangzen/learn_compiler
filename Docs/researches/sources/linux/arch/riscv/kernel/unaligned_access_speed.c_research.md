# Research: sources/linux/arch/riscv/kernel/unaligned_access_speed.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/unaligned_access_speed.c`. Do a warmup. func(dst, src, len); preempt_disable(); For a fixed amount of time, repeatedly try the function, and take the best time in cycles as the measurement.

## Important APIs/Data Structures
Top-level routines include `measure_cycles`, `compare_unaligned_access`, `check_unaligned_access`, `_check_unaligned_access`, `check_unaligned_access_speed_all_cpus`, `for_each_cpu`, `for_each_cpu`, `check_unaligned_access_speed_all_cpus`. Important type declarations include `struct page **pages = param;`; `struct page **bufs = kzalloc_objs(*bufs, cpu_count);`; `struct page *page;`.

## Control Flow
Top-level flow is organized around `measure_cycles`, `compare_unaligned_access`, `check_unaligned_access`, with the remaining helpers covering subordinate paths and validation steps. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/cpu.h>`, `<linux/cpumask.h>`, `<linux/jump_label.h>`, `<linux/kthread.h>`, `<linux/mm.h>`, `<linux/smp.h>`, `<linux/types.h>`, `<asm/cpufeature.h>`, `<asm/hwprobe.h>`, `<asm/vector.h>`, ....

## Integration Points
Registration or externally visible hooks include `arch_initcall_sync(lock_and_set_unaligned_access_static_branch);`; `__setup("unaligned_scalar_speed=", set_unaligned_scalar_speed_param);`; `__setup("unaligned_vector_speed=", set_unaligned_vector_speed_param);`; `riscv_hwprobe_register_async_probe();`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `arch_initcall_sync(lock_and_set_unaligned_access_static_branch);`; `late_initcall(check_unaligned_access_all_cpus);`.
