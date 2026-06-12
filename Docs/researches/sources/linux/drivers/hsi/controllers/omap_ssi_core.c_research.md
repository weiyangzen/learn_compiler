# Research: sources/linux/drivers/hsi/controllers/omap_ssi_core.c

## Purpose
This file implements the OMAP SSI controller-level platform driver. It allocates/registers the HSI controller, maps controller SYS/GDD resources, handles GDD DMA interrupts, manages functional clock rate notifications, creates child port platform devices, and implements controller runtime PM context restore.

## Important APIs/Data Structures
- `platform_omap_ssi_ida` allocates stable controller IDs used in HSI controller device names.
- `ssi_waketest()` is an exported temporary wake-line test hook used by the SSI protocol client.
- `ssi_gdd_complete()`, `ssi_gdd_tasklet()`, and `ssi_gdd_isr()` handle GDD DMA completion and timeout errors.
- `ssi_clk_event()` is a clock notifier that pauses port communication before rate changes and recalculates/restores TX divisors after rate changes.
- `ssi_add_controller()` fills `struct omap_ssi_controller`, maps `sys` and `gdd`, requests the `gdd_mpu` IRQ, gets the `ssi_ssr_fck` clock, registers a clock notifier, and registers the HSI controller.
- `ssi_probe()` and `ssi_remove()` are the platform-driver entry points for compatible `ti,omap3-ssi`.

## Control Flow
- Module init registers the controller platform driver first, then the port platform driver defined in `omap_ssi_port.c`.
- Probe requires a device-tree node, counts available `ti,omap3-ssi-port` children, allocates an HSI controller with that many ports, and stores it as platform data.
- Controller add maps resources, initializes the GDD tasklet/IRQ, allocates the port pointer array, obtains the clock, initializes locks, and calls `hsi_register_controller()`.
- Runtime PM is enabled, hardware init resets GDD, reads the functional clock rate in kHz, and enables GDD clock autogating.
- Probe then creates platform devices for each available SSI port child; those bind to the port driver.
- GDD IRQ disables itself and schedules a high-priority tasklet. The tasklet reads pending GDD logical-channel bits, completes each transfer, acks status, and reenables the IRQ when no pending bits remain.
- Removal unregisters child port devices, removes debugfs, unregisters the HSI controller, kills the GDD tasklet, unregisters the clock notifier, frees the IDA ID, and disables runtime PM.

## Dependencies
- Depends on HSI core allocation/registration APIs, platform device/OF helpers, common clock and clock notifier APIs, runtime PM, DMA mapping, IRQs/tasklets, pinctrl PM state helpers, and debugfs.
- Uses register definitions from `omap_ssi_regs.h` and shared private structures from `omap_ssi.h`.
- Requires device-tree resources named `sys` and `gdd`, IRQ named `gdd_mpu`, clock named `ssi_ssr_fck`, and child nodes compatible with `ti,omap3-ssi-port`.

## Integration Points
- Registers the HSI controller consumed by HSI clients and the per-port platform devices consumed by `omap_ssi_port.c`.
- GDD transfer state is shared with the port file through `omap_ssi_controller.gdd_trn`.
- Clock rate changes call `omap_ssi_port_update_fclk()` in the port implementation.
- Debugfs exposes controller and GDD register dumps below the HSI controller device name when enabled.

## Risks
- GDD completion manipulates DMA mappings, runtime PM references, per-port queues, and interrupt masks across both controller and port locks; lock ordering regressions can deadlock or race completions.
- GDD timeout moves a message to `errqueue` and schedules delayed work; callers must handle completion occurring out of the normal transfer queue path.
- `ssi_waketest()` is controller-specific and explicitly marked as a hack, but exported to protocol code.
- Clock notifier disables wake IRQs and switches pinctrl states around rate changes; missing wake IRQs or unexpected notifier timing can disrupt communication.
- Probe error paths must balance HSI registration, ID allocation, runtime PM, and child device creation.

## Test/Build Signals
- `CONFIG_OMAP_SSI` builds this file into `omap_ssi.o`.
- Runtime probe requires `ti,omap3-ssi` DT nodes and matching resources/IRQ/clock.
- Useful runtime signals are successful controller init log with port count, GDD IRQ activity, debugfs register visibility, and correct suspend/resume restoration of `SSI_GDD_GCR_REG`.
