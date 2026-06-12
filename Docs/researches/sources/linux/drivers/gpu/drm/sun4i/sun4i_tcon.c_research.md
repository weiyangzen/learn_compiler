# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_tcon.c

## Purpose
This file implements the Allwinner timing controller component. It binds TCON instances to display engines, creates CRTCs, initializes channel 0 outputs, programs timings for RGB/LVDS/DSI/HDMI/TV, manages vblank IRQs, and handles SoC-specific output muxing.

## Important APIs/Data Structures
- `struct sun4i_tcon` and `struct sun4i_tcon_quirks` describe hardware channels, LVDS support, mux callbacks, and clock divider constraints.
- Public functions `sun4i_tcon_mode_set()`, `sun4i_tcon_set_status()`, and `sun4i_tcon_enable_vblank()` are used by CRTC/encoder paths.
- Mode-set helpers cover TCON0 CPU/DSI, TCON0 LVDS, TCON0 RGB, and TCON1 HDMI/TV timings.
- `sun4i_tcon_find_engine()` resolves the upstream display engine using OF graph IDs, TCON TOP detection, or legacy traversal.
- Quirk tables map many `allwinner,*-tcon*` compatibles to channel, LVDS, reset, and mux behavior.

## Control Flow
Probe checks panel/bridge deferral for channel 0 and registers a component. Bind finds the matching engine, resets the block, initializes clocks/regmap/IRQ, creates the dot clock for channel 0, creates the CRTC, initializes LVDS or RGB output when available, applies backend mux selection quirks, and adds the TCON to the driver list. Atomic mode-set calls select programming based on encoder type, while status calls enable the global TCON, channel clock, and LVDS PHY where needed. IRQ handling acknowledges vblank/trigger-complete, completes page flips, and calls engine vblank quirks.

## Dependencies
The file depends on Linux component, OF graph, regmap, reset, clk, IRQ, and DRM CRTC/encoder/panel/bridge/vblank helpers. It integrates local CRTC, RGB, LVDS, DSI, DCLK, TCON TOP, and engine APIs.

## Integration Points
It is the bridge between display engines and encoders. RGB/LVDS/DSI use channel 0; HDMI/TV use channel 1. It calls `sun4i_crtc_init()`, `sun4i_rgb_init()`, `sun4i_lvds_init()`, `sun4i_dclk_create()`, and optionally `sun8i_tcon_top_*()` for newer muxing.

## Risks
Device-tree graph compatibility is complex because old DTs used incorrect endpoint IDs. Several register bits and delay calculations are undocumented. LVDS setup depends on optional reset/clock properties, and DSI CPU-interface timing contains BSP-derived constants. Mux callbacks differ by SoC and can affect multi-pipeline routing.

## Test/Build Signals
Build signal is successful compilation across enabled RGB, LVDS, DSI, HDMI, TV, and TCON TOP configurations. Runtime signals include CRTC registration, vblank delivery, page-flip completion, correct channel selection per encoder type, and working output on representative channel 0 and channel 1 paths.
