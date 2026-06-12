# Research: sources/linux/drivers/gpu/drm/panel/panel-raydium-rm69380.c

## Purpose
This driver supports Raydium RM69380-equipped DSI panels, specifically the Lenovo J716F EDO panel. It handles optional dual-DSI wiring, fixed 2560x1600 90 Hz timing, regulator/reset sequencing, initialization commands, and a DCS backlight.

## Important APIs/Data Structures
`struct rm69380_panel` embeds the DRM panel and stores up to two DSI devices, two regulators (`vddio`, `avdd`), and reset GPIO. `rm69380_on` and `rm69380_off` issue DCS/vendor commands through DSI0 while also keeping DSI1 mode flags aligned when present. Backlight ops use large DCS brightness with max 2047.

## Control Flow
Probe allocates the panel, gets regulators and reset GPIO, optionally finds graph remote node 1 and registers a secondary DSI device, stores DSI0, creates DCS backlight, adds the panel, then iterates both possible DSI links to set 4-lane RGB888 burst/non-continuous flags and attach each. Prepare enables regulators, resets, and runs the init/on sequence. Unprepare sends off/sleep, asserts reset, and disables supplies. Mode enumeration uses `drm_connector_helper_get_modes_fixed`.

## Dependencies
The file depends on DRM panel/probe helpers, MIPI DSI multi-context and device registration APIs, OF graph lookup, regulator bulk APIs, GPIO, and backlight.

## Integration Points
The OF compatible is `lenovo,j716f-edo-rm69380`. Dual-DSI integration depends on a secondary graph endpoint at port/index 1; single-DSI operation is allowed if no secondary node exists. The panel uses `prepare_prev_first` and an internal raw DCS backlight.

## Risks
Only DSI0 receives the command stream, so dual-DSI correctness relies on the host/panel split behavior matching that assumption. Secondary DSI registration is probe-order sensitive. Backlight commands go over DSI0 only. The module author string is missing a closing angle bracket in the source metadata, which is cosmetic but visible.

## Test/Build Signals
Runtime checks should verify single- or dual-DSI attach paths, graph endpoint handling, 2560x1600 fixed mode, DCS brightness range, and proper reset/regulator sequencing. Build requires OF graph, DRM MIPI DSI, GPIO, regulator, and backlight support.
