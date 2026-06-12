# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9322.c

## Purpose
This file implements a DRM SPI-controlled DPI panel driver for the Ilitek ILI9322 TFT LCD controller. It supports several input formats and scaling paths, including serial RGB, parallel RGB, YUV, and BT.656 modes, with the D-Link DIR-685 panel as a concrete configured compatible.

## Important APIs/data structures
`struct ili9322_config` is the board-specific configuration: physical size, flips, input mode, regulator-derived voltage settings, sync polarity/mode, and gamma tables. `struct ili9322` stores the device, matched config, DRM panel, regmap, three regulators, reset GPIO, selected input, videomode storage, gamma bytes, and VCOM/VREG encoded values.

The SPI protocol is exposed through a custom `regmap_bus` where bit 7 selects read versus write. Panel callbacks are `ili9322_prepare`, `ili9322_enable`, `ili9322_disable`, `ili9322_unprepare`, and `ili9322_get_modes`.

## Control flow
Probe allocates the panel, requires match data, validates and encodes VREG/VCOM configuration, merges positive/negative gamma nibbles, obtains and constrains `vcc`, `iovcc`, and `vci`, gets optional reset GPIO, sets up 8-bit SPI and regmap, verifies the chip ID, determines the input mode from config or hardware, and registers the panel.

Prepare enables regulators, releases reset, and runs `ili9322_init`, which resets the controller, writes voltage/gamma/polarity/interface/input registers, and logs the selected input. Enable writes normal power-control bits. Disable writes standby power-control bits. Unprepare disables regulators. Mode reporting selects one mode table based on `ili->input`, sets connector bus flags and sync polarities from config, and advertises it as preferred.

## Dependencies
The driver depends on SPI, regmap, DRM panel/mode APIs, regulator bulk APIs, GPIO, OF match data, and MIPI display constants. It also uses video mode headers for panel-style timing support.

## Integration points
OF compatibles include `dlink,dir-685-panel` with a full config and `ilitek,ili9322` with no config, though the probe path requires match data. Board data must provide three supplies and may provide reset GPIO. The output connector is `DRM_MODE_CONNECTOR_DPI`; the SPI bus is only the control channel.

## Risks
A compatible without `.data` reaches the explicit missing-configuration error. Input mode controls both register setup and exposed timing, so mismatch with physical straps can cause unusable output. Voltage and gamma settings are tightly hardware-specific. The VCOM amplitude default branch assigns `ili->vcom_high = U8_MAX`, which looks suspicious because it is in the amplitude handling block.

## Test/build signals
Build should cover SPI, regmap, DRM panel, regulator, GPIO, and OF. Runtime signals include successful SPI setup, chip ID `0x96`, correct selected input log, one advertised DPI mode matching the input, expected bus flags, and power-control writes succeeding during enable/disable.
