# Research: sources/linux/drivers/gpu/drm/tiny/repaper.c

## Purpose
`repaper.c` is a DRM driver for Pervasive Displays RePaper e-ink panels using G2/eTC controller hardware. It implements the full SPI protocol, power sequencing, waveform stages, temperature-adjusted refresh timing, and conversion from XRGB8888 framebuffer data to 1-bit e-paper line data.

## Important APIs/Data Structures
`struct repaper_epd` embeds a DRM device, simple display pipe, connector, SPI device, GPIOs, optional thermal zone, panel geometry, channel select bytes, waveform timing, line buffer, current-frame buffer, and refresh state flags. Enums describe supported panel models, waveform stages, and border-byte behavior. SPI helpers issue command/data/read cycles with special headers. Pixel helpers build per-line scan/data buffers for different panel scan layouts.

## Control Flow
Probe determines the model from OF or SPI ID, coerces a 32-bit DMA mask if needed, allocates DRM state, gets mandatory GPIOs and optional thermal zone/border GPIO, selects mode/channel/timing parameters by model, allocates line/current-frame buffers, creates connector and simple pipe, registers DRM, and starts clients. Pipe enable powers up the panel, waits for busy, validates COG ID/status, programs channel/power/charge-pump registers, and marks the next update non-partial. Dirty updates convert full-frame XRGB8888 to mono, adjust stage timing from thermal data, then run full or partial waveform stage repetitions. Disable sends dummy/nothing frames, handles border discharge, powers down charge pumps, and pulses discharge.

## Dependencies
The driver depends on SPI, GPIOs (`panel-on`, `discharge`, `reset`, `busy`, optional `border`), optional thermal zones, DRM DMA GEM/simple-pipe/shadow helpers, format conversion to mono, and local clock timing.

## Integration Points
OF compatibles and SPI IDs cover `e1144cs021`, `e1190cs021`, `e2200cs021`, and `e2271cs021`. The connector is SPI with fixed modes per model. The optional `pervasive,thermal-zone` property influences refresh duration.

## Risks
Refresh algorithms are timing and temperature sensitive. Partial updates depend on `current_frame` history and are disabled after enable. The driver cannot do region updates; dirty handling always refreshes the whole display. Some disable paths intentionally avoid `drm_dev_enter()` to power off during normal unload. Wrong GPIO polarity or missing charge-pump readiness can leave the panel unpowered or partially refreshed.

## Test/Build Signals
Useful signals are correct model detection, COG ID `0x12`, no timeout waiting for busy/DC-DC, fixed mode enumeration, visible full refresh after first update, shorter partial refresh after history exists, and correct power-off/discharge behavior on remove/shutdown.
