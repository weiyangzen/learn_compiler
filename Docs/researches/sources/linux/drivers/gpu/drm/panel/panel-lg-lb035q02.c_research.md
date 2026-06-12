# Research: sources/linux/drivers/gpu/drm/panel/panel-lg-lb035q02.c

## Purpose
This is a DRM panel driver for the LG.Philips LB035Q02 LCD. The panel is a DPI display configured over SPI and controlled by an enable GPIO.

## Important APIs/data structures
`struct lb035q02_device` embeds `drm_panel` and stores the SPI device plus enable GPIO. `lb035q02_write()` builds a two-transfer SPI message to write a register index and value. `lb035q02_init()` applies the datasheet initialization table. `lb035q02_funcs` exposes `enable`, `disable`, and `get_modes`.

## Control flow
`lb035q02_probe()` allocates a DPI connector panel, stores SPI drvdata, requests the required enable GPIO low, initializes the panel controller over SPI, and adds the DRM panel. `enable()` raises the GPIO; `disable()` drops it. `get_modes()` duplicates a 320x240 fixed mode and sets bus flags for DE-high, sync sampled on positive edge, and pixel data sampled on negative edge.

## Dependencies
The file depends on the SPI core, GPIO consumer API, DRM panel/mode helpers, and a required `"enable"` GPIO. It does not use regulators or DSI.

## Integration points
It binds through `compatible = "lgphilips,lb035q02"` or SPI ID `lb035q02`. The connector type is `DRM_MODE_CONNECTOR_DPI`, so the display controller consumes the advertised parallel RGB timing and bus flags.

## Risks
There is an in-source FIXME noting uncertainty about pixel data sampling edge versus datasheet wording. The panel is initialized during probe rather than `prepare()`, so a later power-management change would need to preserve controller state. GPIO acquisition is mandatory; boards without the property cannot use this driver unchanged.

## Test/build signals
Signals include successful SPI setup, successful init writes, mode publication as 320x240, correct GPIO enable polarity, and visual validation of sampling edge and sync flags on real hardware. Remove should remove the panel and disable the GPIO.
