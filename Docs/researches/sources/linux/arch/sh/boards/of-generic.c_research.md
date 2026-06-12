# Research: sources/linux/arch/sh/boards/of-generic.c

## Purpose
Generic Open Firmware machine-vector glue for SuperH. It bridges device-tree based booting into the SH machine setup path.

## Important APIs/Data Structures
- Functions or entry points: `dummy_smp_setup`, `dummy_prepare_cpus`, `dummy_start_cpu`, `dummy_smp_processor_id`, `dummy_send_ipi`, `sh_of_smp_probe`, `for_each_of_cpu_node`, `noop`, ....
- Data structures: `plat_smp_ops`, `sh_machine_vector`.

## Control Flow
The main flow is organized around `dummy_smp_setup`, `dummy_prepare_cpus`, `dummy_start_cpu`, `dummy_smp_processor_id`, `dummy_send_ipi`, `sh_of_smp_probe`, .... Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/of.h>`, `<linux/of_clk.h>`, `<linux/of_fdt.h>`, `<linux/clocksource.h>`, `<linux/irqchip.h>`, `<asm/clock.h>`, `<asm/machvec.h>`, `<asm/rtc.h>`.
- Observed subsystem dependencies: `IRQ core APIs`.

## Integration Points
- Call-level integration is visible through symbols such as `dummy_smp_setup`, `dummy_prepare_cpus`, `dummy_start_cpu`, `dummy_smp_processor_id`, `dummy_send_ipi`, ....

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
