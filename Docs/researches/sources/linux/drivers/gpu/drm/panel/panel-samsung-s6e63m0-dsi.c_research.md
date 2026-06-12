# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e63m0-dsi.c

## Purpose
This file is the MIPI DSI transport wrapper for the shared Samsung S6E63M0 panel core. It configures the DSI endpoint and provides DCS read/write callbacks consumed by `s6e63m0_probe()`.

## Important APIs/Data Structures
`s6e63m0_dsi_dcs_read()` wraps `mipi_dsi_dcs_read()` for one-byte reads. `s6e63m0_dsi_dcs_write()` sends command payloads, chunking large writes with `MCS_GLOBAL_PARAM` and `S6E63M0_DSI_MAX_CHUNK`. The `mipi_dsi_driver` binds probe/remove to the transport wrapper.

## Control Flow
Probe sets DSI lanes, format, HS/LP rates, and video burst flags, then calls `s6e63m0_probe(dev, NULL, read_cb, write_cb, true)`. If the core probe succeeds, the wrapper attaches to the DSI host; if attach fails, it removes the core panel. Remove detaches from DSI and calls `s6e63m0_remove()`.

## Dependencies
This file depends on DRM MIPI DSI APIs, DRM print/dev logging, and the shared `panel-samsung-s6e63m0.h` interface. It does not contain panel lifecycle logic itself.

## Integration Points
It binds to `samsung,s6e63m0` as a DSI driver named `panel-samsung-s6e63m0`. The `dsi_mode` boolean passed to the core selects DSI-specific panel condition bytes and a DSI connector type.

## Risks
The DSI write path assumes the first byte is the DCS command and all later bytes are parameters. Chunking relies on `MCS_GLOBAL_PARAM` offsets matching the controller behavior. Write callbacks delay 8-9 ms after every logical command, which affects bring-up time but may be required by hardware.

## Test/Build Signals
Build requires this transport plus the shared S6E63M0 core. Runtime signals include successful DSI attach, readable MTP ID through the callback, large gamma/ACL command chunking without errors, and correct panel core mode selection for DSI mode.
