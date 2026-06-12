# Research: sources/linux/arch/riscv/kernel/setup.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/setup.c`. Chen Liqin <liqin.chen@sunplusct.com> Lennox Wu <lennox.wu@sunplusct.com> Nick Kossifidis <mick@ics.forth.gr> The lucky hart to first increment this variable will boot the other cores.

## Important APIs/Data Structures
Top-level routines include `add_resource`, `add_kernel_resources`, `init_resources`, `for_each_reserved_mem_region`, `for_each_mem_region`, `reserve_memblock_reserved_regions`, `for_each_reserved_mem_range`, `parse_dtb`. Important type declarations include `struct resource *res)`; `struct memblock_region *region = NULL;`; `struct resource *res = NULL;`; `struct resource *mem_res = NULL;`; `struct resource *mem = &standard_resources[i];`. Exported symbols include `boot_cpu_hartid`, `qspinlock_key`.

## Control Flow
Top-level flow is organized around `add_resource`, `add_kernel_resources`, `init_resources`, with the remaining helpers covering subordinate paths and validation steps. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/acpi.h>`, `<linux/cpu.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<linux/memblock.h>`, `<linux/sched.h>`, `<linux/console.h>`, `<linux/of_fdt.h>`, `<linux/sched/task.h>`, `<linux/smp.h>`, ....

## Integration Points
Exports symbols for wider kernel use: `boot_cpu_hartid`, `qspinlock_key`. Registration or externally visible hooks include `arch_initcall(reserve_memblock_reserved_regions);`; `static int __init register_kernel_offset_dumper(void)`; `device_initcall(register_kernel_offset_dumper);`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `arch_initcall(reserve_memblock_reserved_regions);`; `device_initcall(register_kernel_offset_dumper);`.
