# Research: sources/linux/drivers/gpu/drm/kmb/kmb_dsi.h

## Purpose
This header defines Keem Bay MIPI DSI/DPHY configuration constants, state structures, register access helpers, and public DSI functions.

## Important APIs/Data Structures
`struct kmb_dsi` embeds a DRM encoder, device/platform pointers, MIPI DSI host/device, bridge, MIPI MMIO, three MIPI clocks, and system clock rate. Numerous enums model controller/DPHY ids, DSI data types, data modes, blanking modes, video modes, and DPHY states. Frame/control structures describe DSI packet sections, timing, and controller configuration. Inline helpers perform MIPI MMIO read/write and bitfield updates.

## Control Flow
The header has no standalone flow. Its structures are filled by `kmb_dsi.c` during host/bridge init, mode setting, DPHY PLL setup, frame generator programming, and encoder creation.

## Dependencies
It depends on DRM encoder and MIPI DSI types, Linux `BIT`, clock types, and KMB MIPI register definitions from `kmb_regs.h` in users.

## Integration Points
`kmb_drv.c` calls host/bridge init, DSI init, MMIO mapping, clock init, encoder init, and unregister. `kmb_crtc.c` calls `kmb_dsi_mode_set` on modeset.

## Risks
Many constants are hardware timing/PLL magic values. `kmb_write_bits_mipi` uses `(1 << num_bits)`, so full-width fields would overflow. The DSI implementation is tightly tailored to 24 bpp and common 1080p timings.

## Test/Build Signals
Build validates declarations against `kmb_dsi.c`. Runtime signals include successful DSI host registration, bridge attachment, MIPI clock enable, DPHY lock, and video output.
