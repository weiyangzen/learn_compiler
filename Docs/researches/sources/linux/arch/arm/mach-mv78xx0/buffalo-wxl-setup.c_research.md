# Research: sources/linux/arch/arm/mach-mv78xx0/buffalo-wxl-setup.c

## Purpose
This C file implements `mach-mv78xx0` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `wxl_init()`, `wxl_pci_init()`, `MACHINE_START()`; registration/entry hooks `MACHINE_START(TERASTATION_WXL, "Buffalo Nas WXL")`; macros/constants `TSWXL_AUTO_SWITCH`, `TSWXL_USB_POWER1`, `TSWXL_USB_POWER2`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/platform_device.h>`, `<linux/ata_platform.h>`, `<linux/mv643xx_eth.h>`, `<linux/ethtool.h>`, `<linux/i2c.h>`, `<linux/gpio.h>`

## Control Flow
The file is reached through architecture hooks such as `MACHINE_START(TERASTATION_WXL, "Buffalo Nas WXL")`. The main execution path centers on `wxl_init()`, `wxl_pci_init()`, `MACHINE_START()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/platform_device.h>`, `<linux/ata_platform.h>`, `<linux/mv643xx_eth.h>`, `<linux/ethtool.h>`, `<linux/i2c.h>`, `<linux/gpio.h>`, `<linux/gpio_keys.h>`, `<linux/input.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `MACHINE_START(TERASTATION_WXL, "Buffalo Nas WXL")`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
