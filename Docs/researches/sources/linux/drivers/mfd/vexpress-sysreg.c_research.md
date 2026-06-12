# Research: sources/linux/drivers/mfd/vexpress-sysreg.c

## Purpose
This file implements the ARM Versatile Express system-register MFD driver. The hardware block is a collection of unrelated board-control registers, so the driver exposes selected portions as generic GPIO children and a syscfg child while preserving compatibility with older device trees.

## Important APIs/Data Structures
- Register offset macros identify system ID, switches, LEDs, flags, MMC, flash, misc, config, and status registers.
- Software nodes provide labels and `ngpios` properties for three `basic-mmio-gpio` children: `sys_led`, `sys_mci`, and `sys_flash`.
- `vexpress_sysreg_cells[]` declares MFD children for LED GPIO, MCI GPIO, flash GPIO, and `vexpress-syscfg`.
- `vexpress_sysreg_probe()` maps the parent MMIO resource, creates a compatibility MCI gpiochip, and registers the MFD cells.

## Control Flow
Probe retrieves the first MMIO resource and maps it. Before adding normal MFD cells, it allocates a `gpio_generic_chip`, configures it against `base + SYS_MCI`, initializes it, sets `ngpio = 2`, and registers it directly. This duplicates the SYS_MCI pseudo-GPIO controller for older trees that addressed MMC control lines through the parent sysreg node. It then calls `devm_mfd_add_devices()` with the parent memory resource so the child resources are offset from the sysreg base.

## Dependencies
- OF platform driver binding compatible `arm,vexpress-sysreg`.
- MMIO mapping, MFD core, `basic-mmio-gpio`, generic GPIO support, software-node property APIs, and platform resources.
- Child driver `vexpress-syscfg` for the SYS_MISC/SYSCFG register window.

## Integration Points
- Device-tree child compatibility strings select individual `basic-mmio-gpio` cells.
- The compatibility gpiochip exposes SYS_MCI lines from the parent node for legacy consumers.
- MFD resource definitions hand the relevant register windows to child devices while the parent owns the full mapped resource.

## Risks
- `devm_ioremap()` maps the resource without requesting it; this matches older style but gives less conflict protection than `devm_platform_ioremap_resource()`.
- The compatibility MCI gpiochip duplicates functionality also represented as an MFD child, so consumers must not assume exclusive ownership of SYS_MCI bits.
- The driver has no explicit remove path because resources are devm-managed; any non-devm child side effects must be handled by child drivers.

## Test/Build Signals
- Build requires OF, platform bus, MFD core, and generic GPIO support.
- Runtime validation should confirm `basic-mmio-gpio` children bind for LED/MCI/flash, `vexpress-syscfg` receives its memory resource, and legacy MMC GPIO consumers still resolve lines from the parent sysreg node.
