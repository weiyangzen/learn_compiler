# Research: sources/linux/drivers/gpu/drm/panel/panel-himax-hx8394.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for HX8394-family panels and one HX8399-based panel using similar command flow. Supported compatibles include HannStar HSD060BHW4, Huiling HL055FHAV028C, Powkiddy X55, and Microchip AC40T08A panels.

## Important APIs/data structures
`struct hx8394` stores the device, DRM panel, optional reset GPIO, `vcc` and `iovcc` regulators, parsed orientation, and matched descriptor. `struct hx8394_panel_desc` stores a fixed mode, lane count, DSI mode flags, pixel format, and init-sequence callback.

The panel functions are `hx8394_prepare`, `hx8394_enable`, `hx8394_disable`, `hx8394_unprepare`, `hx8394_get_modes`, and `hx8394_get_orientation`. Each panel has a separate init sequence of HX8394/HX8399 DCS vendor commands.

## Control flow
Probe allocates the panel, obtains optional reset GPIO, parses orientation, reads match data, assigns DSI lane/format/flags from the descriptor, gets `vcc` and `iovcc`, binds an OF backlight, registers the panel, and attaches to the DSI host.

Prepare asserts reset, enables `vcc` then `iovcc`, deasserts reset, and waits 180 ms. Enable sends the descriptor init sequence, exits sleep, waits 120 ms, and turns display on. Disable enters sleep and waits. Unprepare asserts reset and disables both regulators. Mode reporting duplicates the descriptor mode and copies physical dimensions from it.

## Dependencies
The driver depends on DRM panel APIs, MIPI DSI helpers, OF match and orientation parsing, GPIO, regulators, backlight lookup, and MIPI display command constants.

## Integration points
The OF compatible selects one descriptor and therefore a mode/init sequence. Board data must provide `vcc`, `iovcc`, optional reset GPIO, optional backlight, and orientation. The DSI host consumes the descriptor-selected lane count, pixel format, and video flags.

## Risks
Initialization commands are panel-specific and include undocumented commands. The optional reset GPIO means some boards rely purely on power sequencing. Error recovery in `hx8394_enable` attempts sleep-in after a failed display-on path, but that may also fail if command transport is already broken. Mode dimensions and bus flags are fixed per descriptor.

## Test/build signals
Build signal is successful compilation of the MIPI DSI panel driver with DRM panel, regulator, GPIO, and OF support. Runtime signals include successful regulator/GPIO probing, DSI attach, descriptor mode advertisement, orientation reporting, clean enable after 180/120 ms waits, and no DSI accumulated errors during init/display-on.
