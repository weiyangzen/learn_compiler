# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi_vbt_defs.h

## Purpose
`intel_dsi_vbt_defs.h` defines the packed firmware data contract for DSI VBT MIPI sequence blocks, DSI configuration, and panel power sequencing data.

## Important APIs/data structures
`enum mipi_seq` names sequence IDs such as reset, init OTP, display on/off, backlight on/off, tear on/off, and power on/off. `enum mipi_seq_element` names bytecode elements for send packet, delay, GPIO, I2C, SPI, and PMIC. `struct mipi_config` is a packed bitfield representation of VBT DSI general parameters, port description, controller parameters, LP byte clock, DPHY flags, timeout/timing values, DPHY params, and GPIO indices. `struct mipi_pps_data` stores panel/backlight delays in 100us units.

## Control flow
The header has no executable flow. `intel_dsi_vbt.c` reads these structures from connector VBT data, converts fields into `struct intel_dsi`, and interprets sequence IDs/elements during panel sequencing.

## Dependencies
The header includes Linux integer types and otherwise stands alone.

## Integration points
The definitions align BIOS VBT block data with i915 DSI initialization. Constants for pixel format, transfer mode, dual link, PWM source, byte clock, and rotation are consumed by DSI setup code.

## Risks
The structures are packed firmware ABI definitions; layout changes would break parsing. The file notes that the VBT spec swaps assert/deassert reset naming, so the enum intentionally uses corrected names to reduce call-site confusion.

## Test/build signals
Build coverage validates consumers' field names. Runtime signals are correct parsing of VBT DSI parameters, sane sequence dispatch, and correct delay/unit conversion by `intel_dsi_vbt_init()`.
