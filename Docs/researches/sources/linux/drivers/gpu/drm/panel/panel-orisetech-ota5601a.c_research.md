# Research: sources/linux/drivers/gpu/drm/panel/panel-orisetech-ota5601a.c

## Purpose
This SPI/regmap driver supports Orisetech OTA5601A TFT LCD panels, currently exposed through the Focaltech GPT3 compatible. It configures the controller over 3-wire SPI and provides a DPI panel with fixed 640x480 modes and RGB bus metadata.

## Important APIs/Data Structures
`struct ota5601a_panel_info` stores mode array, physical size, bus format, and bus flags. `struct ota5601a` stores the DRM panel, regmap, power regulator, matched panel info, and reset GPIO. `ota5601a_panel_regs` is the controller initialization table. `OTA5601A_CTL` and values `OTA5601A_CTL_ON/OFF` control panel enable state.

## Control Flow
Probe allocates a DPI panel, takes panel info from the SPI device ID driver data, gets power and reset GPIO, configures SPI as 8-bit `SPI_MODE_3 | SPI_3WIRE`, initializes regmap, resolves backlight, and adds the panel. Prepare enables power, pulses reset, waits, writes all controller registers, and delays 120 ms. Enable writes the control register on and waits before backlight; disable writes it off. Unprepare asserts reset and disables power. Remove removes the panel, then disables and unprepares it.

## Dependencies
The driver uses SPI, REGMAP_SPI, regulator, GPIO, DRM panel/mode APIs, media bus format constants, and `drm_panel_of_backlight`.

## Integration Points
The SPI ID table maps `"gpt3"` to `gpt3_info`; the OF compatible is `focaltech,gpt3`. The panel connector is DPI, with RGB888 1x24 bus format and positive-edge sampling. Mode enumeration returns 640x480 60 Hz and 50 Hz modes.

## Risks
The OF match entry has no `.data`; panel info is obtained from the SPI ID path, so modalias/device creation must supply a matching ID. Initialization contains undocumented registers and page shifts. Remove calls panel power-down callbacks after unregistering the panel, which assumes callbacks remain safe.

## Test/Build Signals
Build signals are SPI/regmap and DRM panel compilation. Runtime signals include SPI setup success, `regmap_multi_reg_write` success, two modes exported, bus format set, and backlight delay after enable.
