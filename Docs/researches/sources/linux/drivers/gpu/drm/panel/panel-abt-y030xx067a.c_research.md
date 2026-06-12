# Research: sources/linux/drivers/gpu/drm/panel/panel-abt-y030xx067a.c

## Purpose
Implements a DRM SPI/DPI panel driver for the Asia Better Technology Y030XX067A 320x480 IPS LCD panel.

## Important APIs/data structures
- Register bit macros describe the panel's 8-bit SPI configuration registers.
- `struct y030xx067a_info` stores supported display modes, physical size, bus format, and bus flags.
- `struct y030xx067a` stores the DRM panel, SPI device, regmap, panel descriptor, power regulator, and reset GPIO.
- `y030xx067a_init_sequence[]` is a `reg_sequence` table written during prepare.
- DRM panel callbacks implement prepare, unprepare, enable, disable, and get-modes.

## Control flow
- Probe allocates a DRM DPI panel, initializes an SPI regmap, reads match data, gets the `power` regulator and reset GPIO, wires optional DT backlight, and registers the panel.
- Prepare enables power, toggles reset, then writes the full init sequence through `regmap_multi_reg_write()`.
- Enable sets `REG06_XPSAVE` and optionally delays before backlight use; disable clears that bit.
- Unprepare asserts reset and disables the regulator.
- Get-modes duplicates two fixed modes, fills connector bpc/size, and advertises RGB888 delta bus format and bus flags.
- Remove unregisters, disables, and unprepares the panel.

## Dependencies
Uses Linux SPI, regmap, regulator, GPIO, delay, OF, and DRM panel/modes APIs. Kconfig selects `REGMAP_SPI` and depends on OF/SPI.

## Integration points
Bound through OF compatible `abt,y030xx067a`. A display controller consumes the registered DPI panel and its bus format/flags. Optional backlight comes from `drm_panel_of_backlight()`.

## Risks
The init sequence is hardware-specific and lacks readback verification. Error during register writes disables power but leaves reset sequencing dependent on previous state. Enable/disable ignore return values from regmap bit operations. Timing ranges are broad and hardware-sensitive.

## Test/build signals
Build with `CONFIG_DRM_PANEL_ABT_Y030XX067A`. Runtime signals include SPI regmap init, regulator/reset acquisition, mode advertisement for 50 Hz and 60 Hz, visible panel after prepare/enable, and clean power-down on remove.
