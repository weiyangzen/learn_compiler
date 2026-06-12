# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_tcon.h

## Purpose
This header defines the TCON register map, bitfield macros, core TCON state, quirk structure, and exported API used by the Allwinner DRM pipeline.

## Important APIs/Data Structures
- Register macros cover global control/interrupts, TCON0 timing, CPU/DSI, LVDS, IO polarity/tristate, TCON1 timing, CEU/gamma/fill, and LVDS analog registers.
- `struct sun4i_tcon_quirks` records channel availability, LVDS capabilities, mux/reset needs, polarity placement, dot-clock divider minimum, and optional callbacks.
- `struct sun4i_tcon` stores device/DRM/regmap/clock/reset/CRTC/list state.
- Exported functions include `sun4i_tcon_mode_set()`, `sun4i_tcon_set_status()`, `sun4i_tcon_enable_vblank()`, `sun4i_tcon_find_bridge()`, and `sun4i_tcon_find_panel()`.

## Control Flow
The header has no executable flow, but its macros and structures control how `sun4i_tcon.c` writes timing, channel enable, interrupt, and PHY registers.

## Dependencies
It depends on DRM CRTC declarations, Linux list/kernel/reset/mod_devicetable types, and local code that supplies `sun4i_tcon_of_table`.

## Integration Points
Other sun4i display files use this header to access TCON state and call mode/status/vblank helpers. Device matching is exported so higher-level driver code can identify TCON nodes.

## Risks
Register macros encode many off-by-one hardware fields. Incorrect use of `crtc_*` versus adjusted-mode fields can misprogram timing. Quirk flags are tightly coupled to SoC compatible tables and DT topology.

## Test/Build Signals
Build signal is successful use from TCON, RGB, LVDS, DSI, and DCLK sources. Runtime validation comes from correct timing register programming, vblank interrupts, and output-specific channel enable behavior.
