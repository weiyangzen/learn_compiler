# Research: sources/linux/arch/sh/drivers/push-switch.c

## Purpose
Platform push-switch input driver for SH boards. It converts board IRQs and register state into a standardized key or switch event source.

## Important APIs/Data Structures
- Functions or entry points: `switch_show`, `switch_timer`, `switch_work_handler`, `switch_drv_probe`, `switch_drv_remove`, `switch_init`, `switch_exit`.
- Data structures: `platform_driver`.
- Key macros or constants: `DRV_NAME`, `DRV_VERSION`.

## Control Flow
The main flow is organized around `switch_show`, `switch_timer`, `switch_work_handler`, `switch_drv_probe`, `switch_drv_remove`, `switch_init`, .... Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/slab.h>`, `<linux/module.h>`, `<linux/interrupt.h>`, `<linux/platform_device.h>`, `<asm/push-switch.h>`.
- Observed subsystem dependencies: `IRQ core APIs`, `platform-device registration`.

## Integration Points
- Links low-level board IRQ sources to the input or platform-device layers that consume push-switch events.
- Call-level integration is visible through symbols such as `switch_show`, `switch_timer`, `switch_work_handler`, `switch_drv_probe`, `switch_drv_remove`, ....

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
