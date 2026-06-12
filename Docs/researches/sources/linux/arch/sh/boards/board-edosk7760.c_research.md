# Research: sources/linux/arch/sh/boards/board-edosk7760.c

## Purpose
Describes the EDOSK7760 platform by publishing its NOR flash, two SH7760 I2C controllers, and SMC91x
Ethernet device as platform resources.

## Important APIs/Data Structures
Important objects are the NOR flash partition table and `physmap-flash` device, the two
`sh7760_i2c*_dev` platform devices with shared `sh7760_i2c_platdata`, the `smc91x_dev`, and
`init_edosk7760_devices()`.

## Control Flow
The control flow is compact: a `device_initcall()` first selects plain IRQ pin mode with
`plat_irq_setup_pins(IRQ_MODE_IRQ)`, then registers all four platform devices in one batch. Unlike
some other board files, the machine vector is essentially just a name and does not carry a dedicated
setup or IRQ callback.

## Dependencies
Depends on the SH7760 I2C platform driver, SMC91x, physmap flash, platform-device support, and SH
interrupt helpers. All addresses and event codes are board-specific constants.

## Integration Points
Integration is primarily with generic drivers that probe off these platform devices. The board file
is responsible for turning fixed hardware blocks into discoverable Linux devices without any device
tree.

## Risks
Risks are hardcoded-resource drift and the sparse machine-vector setup: because there is almost no
dynamic validation, an incorrect address or IRQ silently becomes a failed probe. The two I2C
controller instances also share one platdata object, so any later per-instance divergence would
require refactoring.

## Test/Build Signals
Build signals are the single `device_initcall()` and the presence of `mv_edosk7760`. There are no
explicit tests or sanity checks in the file.
