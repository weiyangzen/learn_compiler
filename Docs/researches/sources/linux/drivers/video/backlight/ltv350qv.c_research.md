# Research: sources/linux/drivers/video/backlight/ltv350qv.c

## Purpose
`ltv350qv.c` drives the Samsung LTV350QV SPI LCD panel. It programs interface, timing, power, VCOM, and gamma registers and exposes LCD class power control.

## Important APIs/Data Structures
`struct ltv350qv` stores SPI device, LCD device, and current/saved power state. Register and bit definitions come from `ltv350qv.h`. `ltv_ops` implements LCD power set/get.

## Control Flow
Probe sets up state, registers the LCD device, and powers the panel on. `ltv350qv_power_on()` writes display interface, data control, entry mode, gate/source timing, gamma, and power/VCOM registers with delays. `ltv350qv_power_off()` reduces drive/supply currents and disables power. Suspend saves state and powers off; resume restores it; shutdown powers off.

## Dependencies
It depends on SPI, delay helpers, PM sleep, LCD class support, and the local `ltv350qv.h` register definitions.

## Integration Points
It binds as `spi:ltv350qv`. The LCD class exposes power control while framebuffer/display hardware supplies pixel data through the configured panel interface.

## Risks
Register values are specific to the panel and board timing. The driver does not read back state, so failures depend on SPI return codes and visible behavior. Power sequencing must be preserved to avoid unstable panel output.

## Test/Build Signals
Build requires SPI and LCD support. Runtime signals include successful LCD registration, SPI writes during init/powerdown, visible display after power-on, and suspend/resume restoration.
