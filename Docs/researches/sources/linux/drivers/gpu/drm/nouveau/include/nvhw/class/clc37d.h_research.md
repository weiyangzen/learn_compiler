# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc37d.h

## Purpose
`clc37d.h` defines the NVC37D display core class ABI. It covers notifier memory layout, update/notifier methods, interlock flags, SOR ownership/protocol control, window usage bounds, per-head timing, cursor, output LUT, CRC, pixel clock, procamp, scaling, and dither controls.

## Important APIs/data structures
`NV_DISP_NOTIFIER_*` defines a 16-byte notifier record with present count, field, flip type, status, and 64-bit timestamp split into low/high words. `NVC37D_UPDATE` carries special-handling and interrupt-inhibit fields. Notifier methods bind notifier DMA and configure notification mode, offset, and enable state.

Interlock methods include cursor/core interlocks and a 32-bit window interlock mask. `NVC37D_SOR_SET_CONTROL(a)` supports owner masks for HEAD0 through HEAD7 and protocols including LVDS, TMDS, DP, DSI, and custom. Window methods use a `0x80` stride and report format, rotated-format, scaler, LUT, and upscaling bounds. Head methods use a `0x400` stride and cover procamp, output resource control, pixel clocks, dither, usage bounds, viewport sizes, raster timing, cursor DMA/offset/control/composition, output LUT, and CRC.

## Control flow
There is no function body. Runtime control is a hardware method sequence: bind notifier memory, set interlocks, assign outputs/windows, program head timing and resources, then issue `NVC37D_UPDATE`. Interlock masks determine which cursor, core, and window state updates must be synchronized with the update. The notifier status fields then report update/present progress through memory.

## Dependencies
The header has no includes and is guarded by `_clC37d_h_`. It depends on display-engine method submission, notifier DMA memory, per-head/per-window indexing, SOR output topology, cursor and LUT DMA allocations, and CRC buffer handling.

## Integration points
This file is a central integration point for NVC37D display modesetting. It connects atomic display state to hardware methods for heads, windows, outputs, cursors, LUTs, and CRC capture. It also defines the notifier format used by synchronization or event code that waits for display updates.

## Risks
The class spans many state domains, so partial or inconsistent programming can produce visible glitches, wrong output routing, invalid timings, or stale notifier status. Interlock masks are correctness-critical for atomicity; missing an interlock can latch related state on different frames. Window usage bounds and head usage bounds must match actual hardware limits or later programming may use unsupported formats, scalers, or LUTs. Dense per-head/per-window strides make off-by-one index bugs costly.

## Test/build signals
Build validation is macro inclusion only. Runtime validation should include notifier status/timestamp checks, update special-handling paths, SOR assignment for each supported protocol, window format-bound reporting, raster timing modesets, cursor enable and composition, LUT programming, CRC capture, and interlocked multi-plane updates.
