# Research: sources/linux/drivers/gpu/drm/panel/panel-tpo-tpg110.c

## Purpose
This file implements a SPI-controlled DRM panel driver for the TPO TPG110 LTPS TFT LCD driver chip. The chip can drive different attached LCDs, so the driver detects the configured resolution from hardware and uses DT-provided physical dimensions.

## Important APIs/data structures
`struct tpg110_panel_mode` maps a detected resolution magic value to a DRM mode and bus flags. `struct tpg110` stores the device, SPI device, DRM panel, detected mode, physical dimensions, and reset GPIO. `tpg110_readwrite_reg()` implements the controller's unusual 3-wire SPI read/write format, including 7-bit address transfer for reads and Hi-Z turnaround.

## Control flow
Probe allocates the panel, reads `width-mm` and `height-mm`, gets the `grestb` reset GPIO, configures SPI for 8-bit 3-wire Hi-Z, starts the chip, binds a backlight, stores driver data, and adds the panel. Startup deasserts reset, writes/reads a test register, logs chip ID, reads resolution from `CTRL1`, normalizes one dual-scan code, finds the matching mode, reads `CTRL2`, and switches resolution/standby control to software. `enable()` sets the power-management bit. `disable()` clears it. `get_modes()` duplicates the detected mode and applies DT dimensions and bus flags.

## Dependencies
The driver depends on SPI, GPIO, OF property parsing, DRM panel/modes, bit operations, delay helpers, and optional panel backlight binding.

## Integration points
The SPI driver matches `tpo,tpg110`. DRM exposes a DPI connector mode based on detected hardware state rather than a fixed compatible-specific table. Board DT must provide physical dimensions and the reset GPIO.

## Risks
`tpg110_readwrite_reg()` returns a `u8`, so negative SPI errors are truncated when propagated through read paths. In `disable()` and `enable()`, the code calls `tpg110_read_reg(tpg, TPG110_CTRL2_PM)` and writes `TPG110_CTRL2_PM`, but `TPG110_CTRL2_PM` is a bit mask rather than the `TPG110_CTRL2` register address; this deserves careful review. Probe logs missing width/height but does not fail, so dimensions may be zero. Unsupported detected modes fail probe.

## Test/build signals
Build with SPI, GPIO, and DRM panel support. Runtime validation should test SPI communication, chip ID logging, resolution detection, software standby control, correct mode and physical dimensions, and enable/disable behavior on hardware.
