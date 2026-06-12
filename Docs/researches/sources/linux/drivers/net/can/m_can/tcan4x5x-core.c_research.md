# Research: sources/linux/drivers/net/can/m_can/tcan4x5x-core.c

## Purpose
`tcan4x5x-core.c` is the SPI transport and device-control driver for TI TCAN4x5x CAN transceivers/controllers that embed Bosch M_CAN IP. It powers and identifies the chip, configures TCAN-specific interrupts and modes, maps M_CAN operations through regmap, and registers the common M_CAN class as a peripheral device.

## Important APIs/data structures
The file defines TCAN register offsets and interrupt/mode bits, `struct tcan4x5x_version_info` for device variants, and `tcan4x5x_ops` implementing `m_can_ops` over regmap. `struct tcan4x5x_priv` comes from `tcan4x5x.h` and contains the embedded class device, regmap, SPI device, GPIOs, regulator, and SPI buffers.

## Control flow
SPI probe allocates an M_CAN class device, validates the configured Message RAM size against TCAN MRAM, obtains optional `vsup`, reads or defaults the CAN clock, sets SPI to 8 bits, initializes regmap, enables power, resets through GPIO or software reset, reads TCAN ID registers, disables unused wake/state pins for variants that need it, reads DT options, disables and clears interrupts, enables wakeup if requested, and registers the M_CAN class. When the class starts the controller, `tcan4x5x_init()` wakes the chip, clears status/interrupts, enables TCAN interrupt routing, masks error status, switches to normal mode, and applies `ti,nwkrq-voltage-vio` if requested. Deinit returns the chip to standby. Suspend/resume wrap common M_CAN PM and IRQ wake.

## Dependencies
This file depends on SPI, regmap, GPIO descriptors, regulators, clocks, device tree properties, and `m_can.h`. It depends on `tcan4x5x-regmap.c` for the custom SPI regmap bus and on `tcan4x5x.h` for private state.

## Integration points
It is a peripheral M_CAN transport: the common class uses RX offload, threaded IRQ, and queued TX work for it. Device tree bindings provide compatible `ti,tcan4x5x`, optional GPIOs, clock, regulator, wakeup source, and `bosch,mram-cfg`.

## Risks
Clock frequency outside 20-40 MHz rejects probe. SPI/regmap access must honor the TCAN command format and max transfer sizes. GPIO availability differs by variant; failing to disable absent wake/state pins can leave the chip in an unusable state. A duplicated `return ret;` appears in `tcan4x5x_init()` after enabling interrupts; it is unreachable-looking redundancy but should be treated carefully if editing nearby error paths.

## Test/build signals
Build requires SPI, REGMAP_SPI via Kconfig, and the composite `tcan4x5x` object. Runtime signals include detected device version logs, successful regulator/GPIO setup, CAN netdevice registration, normal/standby mode transitions on open/close or suspend, IRQ wake behavior for wakeup-source nodes, and RX/TX over SPI without regmap range errors.
