# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi_vbt.c

## Purpose
`intel_dsi_vbt.c` parses DSI configuration from VBT data, executes VBT MIPI sequence bytecode, and initializes GPIO/I2C/PMIC side effects needed by DSI panels.

## Important APIs/data structures
Exports are `intel_dsi_vbt_init()`, `intel_dsi_vbt_gpio_init()`, `intel_dsi_vbt_exec_sequence()`, and `intel_dsi_log_params()`. Important internals include `exec_elem[]`, mapping MIPI sequence element IDs to executor functions, and `struct i2c_adapter_lookup` for ACPI I2C discovery.

## Control flow
Sequence execution starts from a per-sequence VBT byte stream, skips the sequence byte and optional sequence size, then dispatches element opcodes until `MIPI_SEQ_ELEM_END`. SEND_PKT builds MIPI DSI generic/DCS transfers with LP/HS mode and virtual channel settings. DELAY sleeps in microseconds. GPIO paths select native ICL+ display GPIOs or SoC GPIO lookup-table helpers for VLV/CHV/BXT. I2C builds a one-message register write, with ACPI adapter resolution when needed. PMIC delegates to `intel_soc_pmic_exec_mipi_pmic_seq_element()` when configured. Initialization copies VBT config into `struct intel_dsi`, computes dual-link and burst-mode pixel clocks, converts PPS delays to milliseconds, and attaches DSI devices.

## Dependencies
The file depends on Linux GPIO, pinctrl, PMIC, ACPI/I2C helpers, DRM logging/EDID, MIPI display opcodes, display register access, DSI structures, GMBUS/PPS/VLV DSI registers, and sideband access.

## Integration points
It consumes parsed connector VBT DSI config/sequence/pps data and fills `intel_dsi`. Panel enable/disable/backlight paths call sequence execution. GPIO initialization compensates for incomplete BYT/CHT VBT sequences.

## Risks
The sequence interpreter trusts firmware byte streams but performs only size consistency checks when sequence version provides sizes. Pointer casts to unaligned VBT data appear in several paths, while PMIC uses unaligned helpers. GPIO lookup tables are temporary and platform-specific, with comments noting unclear spec behavior.

## Test/build signals
Runtime signals include `intel_dsi_log_params()` output, successful execution of power/reset/display/backlight sequences, no "Inconsistent operation size" errors, valid I2C adapter lookup, and working GPIO-controlled panel/backlight paths on VLV/CHV/BXT/ICL.
