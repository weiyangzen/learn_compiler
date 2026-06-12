# Research: sources/linux/drivers/gpu/drm/panel/panel-sharp-ls037v7dw01.c

## Purpose

This file implements a DRM platform panel driver for the Sharp LS037V7DW01 LCD panel. It is a DPI panel driver with a fixed 480x640 mode, explicit control GPIOs for reset, enable, mode, and scan direction, and a single `envdd` regulator.

## Important APIs/Data Structures

`struct ls037v7dw01_panel` embeds `struct drm_panel`, stores its `platform_device`, the `envdd` regulator, and five GPIO descriptors: `resb_gpio`, `ini_gpio`, `mo_gpio`, `lr_gpio`, and `ud_gpio`. The mode GPIOs encode resolution and scan direction: mode 0 selects 480x640 when low, and the direction GPIO comments indicate conventional horizontal and vertical scanning when high. `ls037v7dw01_funcs` provides the full DRM panel lifecycle: disable, unprepare, prepare, enable, and get_modes.

## Control Flow

Probe allocates a managed `DRM_MODE_CONNECTOR_DPI` panel, stores platform driver data, gets the `envdd` regulator, obtains required `enable`, `reset`, and three indexed `mode` GPIOs, then adds the DRM panel. Prepare only enables the regulator. Enable waits 50 ms, deasserts reset, and asserts enable. Disable deasserts enable and reset, then waits 100 ms for at least five vsyncs. Unprepare disables the regulator. Remove removes the panel and explicitly calls disable and unprepare to leave hardware powered down.

## Dependencies

The driver depends on Linux platform device, OF, regulator, GPIO, delay, and DRM connector/mode/panel APIs. Device tree must provide compatible `sharp,ls037v7dw01`, an `envdd` regulator, required `enable` and `reset` GPIOs, and three indexed `mode` GPIOs. The connected display controller must support the panel's DPI timing and bus flags.

## Integration Points

The module registers a `platform_driver` named `panel-sharp-ls037v7dw01`. It exposes a single preferred 480x640 mode with negative hsync/vsync flags and physical size 56 mm by 75 mm. Connector display info receives bus flags for DE high, sync sampled on positive edge, and pixel data sampled on negative edge. There is no backlight integration in this driver.

## Risks

The bus flag comment contains a known uncertainty: the datasheet says pixel data is sampled on the rising edge, while older platform code indicated negative-edge sampling. This should be checked on real hardware. All GPIOs are required, so device-tree mistakes fail probe. The mode and scan-direction GPIOs are requested low and never changed after probe; if board wiring needs different orientation or mode, this driver would need changes. Remove calls disable/unprepare after panel removal, which is intentional cleanup but can surface errors only indirectly.

## Test/Build Signals

Build testing should include platform, GPIO, regulator, and DRM panel support. Runtime signals include successful acquisition of all five GPIOs, one preferred 480x640 mode, correct physical dimensions, and no regulator errors during prepare/unprepare. Hardware testing should verify scan direction, active resolution, sync polarity, and pixel sampling edge because those are board-visible even when the driver probes successfully.
