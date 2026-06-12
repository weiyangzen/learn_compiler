# Research: sources/linux/arch/arm/mach-orion5x/board-mss2.c

## Purpose
Support glue for the Maxtor Shared Storage II. It provides a simple two-controller PCI bring-up path and installs a board-specific power-off sequence that intentionally reboots into a bootloader idle state.

## Important APIs/Data Structures
Notable callable symbols: `mss2_pci_map_irq`, `orion5x_pci_map_irq`, `mss2_pci_init`, `pci_common_init`, `subsys_initcall`, `mss2_power_off`, `readl`, `writel`.
Notable structs/types: `pci_dev`, `hw_pci`.

## Control Flow
The PCI path is installed at `subsys_initcall` time through `mss2_pci_init()`. Separately, `mss2_init()` registers a board-specific power-off callback that actually asserts soft reset so the bootloader can park the system in an idle mode.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `asm/mach-types.h`, `asm/mach/arch.h`, `asm/mach/pci.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `register_platform_power_off`, `pci_common_init`, `subsys_initcall`, `orion5x_pci_sys_setup`, `orion5x_pci_sys_scan_bus`.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); hooks into early subsystem init.
