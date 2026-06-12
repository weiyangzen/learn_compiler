# Research: sources/linux/arch/arm/mach-omap1/board-osk.c

## Purpose
Board file for the TI OMAP5912 OSK. It registers NOR flash, Ethernet, CompactFlash, TPS65010-managed LEDs and power rails, USB host/device wiring, and attached I2C peripherals while correcting board-specific timing and IRQ setup.

## Important APIs/Data Structures
- `osk_partitions` and `physmap_flash_data`: board flash layout with `omap1_set_vpp()` VPP control.
- `smc91x_platdata` and `osk5912_smc91x_resources`: Ethernet controller resources and LED wiring.
- `tps65010_board tps_board`: callback table that acquires/reset GPIOs, configures regulators, and registers `leds-gpio`.
- `osk_irq_gpio_table` and `osk_usb_gpio_table`: named GPIO mappings for IRQ and USB power/overcurrent consumers.

## Control Flow
- `osk_init()` performs low-level SMC91x and CF timing setup, fixes NOR timing if U-Boot left CS3 misconfigured, then derives IRQ resources from GPIO descriptors.
- After device registration it configures USB transceiver mode, starts OMAP USB, brings up serial, resolves the TPS65010 IRQ, and registers I2C bus 1 with attached codec and PMIC.
- TPS65010 probe later invokes `osk_tps_setup()` to claim PMIC GPIOs, configure power rails, and register board LEDs.

## Dependencies
- Depends on `flash.h`, `mux.h`, `hardware.h`, `usb.h`, and `common.h`.
- Integrates with `tps65010`, `smc91x`, `omap_cf`, `physmap-flash`, `omapfb`, and OMAP USB/I2C helpers.

## Integration Points
- Uses `omap_cs3_phys()` from `hardware.h` to cope with boot-mode dependent flash mapping.
- Hands flash write-protect control to `omap1_set_vpp()` and bus creation to `omap_register_i2c_bus()`.
- Uses GPIO lookup tables as the bridge between board wiring and generic device drivers.

## Risks
- Several code paths assume bootloader state may be wrong and patch hardware timing registers directly; missing those fixes can produce storage/network instability.
- CompactFlash and Ethernet IRQs are synthesized from GPIO descriptors at boot, so lookup-table failures become missing resources.
- TPS65010 setup owns reset/power GPIOs across setup/teardown; probe order errors can leave Ethernet or DSP rails in the wrong state.

## Test/Build Signals
- Build signals include optional drivers for `TPS65010`, `SMC91X`, OMAP USB, and OMAP I2C.
- Runtime signals are successful flash, Ethernet, CF, TPS65010, and codec enumeration plus absence of CRC or packet-header failures tied to the board timing workarounds.
