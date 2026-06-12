# Research: sources/linux/arch/arm/mach-omap1/board-ams-delta.c

## Purpose
Board bring-up file for the Amstrad E3/Delta OMAP1 platform. It maps board-specific latch and modem regions, configures muxing and GPIO dependencies, and registers the keypad, NAND, LCD, LEDs, audio, serio keyboard, regulators, and a late serial8250 modem device.

## Important APIs/Data Structures
- `ams_delta_io_desc`: extra `map_desc` entries for latch1, latch2, and modem windows on top of `omap1_map_io()`.
- `platform_device_info` and `platform_device` instances for latch GPIO expanders, keypad, NAND, LCD, audio helpers, regulators, and modem.
- `gpiod_lookup_table` and `software_node` tables: bind consumer names to synthetic GPIO providers before device tree is available.
- `ams_delta_modem_ports`: `plat_serial8250_port` array with `pm` callback and dynamically assigned IRQ.

## Control Flow
- `ams_delta_map_io()` installs the common OMAP1 mappings and then the board-specific latch/modem windows.
- `ams_delta_init()` muxes UART/camera pins, initializes latch2 safe defaults, registers base devices, then wires regulators and GPIO lookup tables after consumer devices exist.
- `omap_gpio_deps_init()` runs before dependent peripherals so FIQ/serio/modem IRQ setup can obtain GPIO chips.
- `ams_delta_modem_init()` is delayed to `arch_initcall_sync` so OMAP serial ports already own their tty slots before the modem `serial8250` device appears.

## Dependencies
- Depends on `hardware.h`, `iomap.h`, and `common.h` for register space, machine hooks, and OMAP1 core init.
- Uses GPIO, regulator, MTD NAND GPIO, serial8250, omapfb, keypad, and software-node frameworks from the wider kernel.
- Relies on `board-ams-delta.h` pin numbering and `ams-delta-fiq.h` for FIQ-assisted keyboard/serio setup.

## Integration Points
- Calls `omap_serial_init()`, `omap_register_i2c_bus()`, `omap1_usb_init()`, and `omapfb_set_lcd_config()` to hand control to shared OMAP1 subsystems.
- Exposes the modem reset line through a fixed regulator that both the codec and `serial8250.1` consume.
- Registers latch-backed GPIO providers first, then attaches lookup tables so board devices can resolve named GPIOs without DT.

## Risks
- Init order is fragile: the file explicitly delays regulator and lookup-table registration until consumer `dev_name` strings exist.
- Safe latch2 defaults are critical; wrong power/reset polarity can corrupt the keyboard, expose NAND too early, or break modem probe.
- Modem IRQ wiring is assigned dynamically from a GPIO chip dependency, so missing GPIO registration cascades into serial probe failure.

## Test/Build Signals
- Build signals are the `CONFIG_MACH_AMS_DELTA` board image plus the optional serial8250, GPIO, MTD, regulator, and omapfb pieces this file references.
- Runtime signals include successful registration of the latch GPIO devices, keypad/serio probe, NAND appearance, LED registration, and late `serial8250` modem probe without regulator deferral loops.
