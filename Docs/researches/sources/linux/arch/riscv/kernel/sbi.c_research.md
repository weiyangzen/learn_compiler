# Research: sources/linux/arch/riscv/kernel/sbi.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/sbi.c`. SBI initialilization and all extension implementation. default SBI version is 0.1 unsigned long sbi_spec_version __ro_after_init = SBI_SPEC_VERSION_DEFAULT; EXPORT_SYMBOL(sbi_spec_version);

## Important APIs/Data Structures
Top-level routines include `__sbi_v01_cpumask_to_hartmask`, `for_each_cpu`, `sbi_console_putchar`, `sbi_console_getchar`, `sbi_shutdown`, `__sbi_set_timer_v01`, `__sbi_send_ipi_v01`, `__sbi_rfence_v01`. Important type declarations include `struct sbiret ret;`; `struct sbiret ret = {0};`; `struct sbiret ret = {0};`; `struct fwft_set_req {`; `struct fwft_set_req *req = arg;`; `struct sbiret ret;`. Exported symbols include `sbi_spec_version`, `sbi_console_putchar`, `sbi_console_getchar`, `sbi_shutdown`, `sbi_send_ipi`, `sbi_remote_fence_i`.

## Control Flow
Top-level flow is organized around `__sbi_v01_cpumask_to_hartmask`, `for_each_cpu`, `sbi_console_putchar`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/bits.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<linux/pm.h>`, `<linux/reboot.h>`, `<asm/sbi.h>`, `<asm/smp.h>`, `<asm/tlbflush.h>`.

## Integration Points
Exports symbols for wider kernel use: `sbi_spec_version`, `sbi_console_putchar`, `sbi_console_getchar`, `sbi_shutdown`, `sbi_send_ipi`, `sbi_remote_fence_i`. Registration or externally visible hooks include `register_platform_power_off(sbi_shutdown);`; `register_platform_power_off(sbi_srst_power_off);`; `register_restart_handler(&sbi_srst_reboot_nb);`. Within the allowed subset, `for_each_cpu` is referenced by `sys_hwprobe.c`, `unaligned_access_speed.c`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
