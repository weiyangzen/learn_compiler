# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi_regs.h

## Purpose
This header defines register offsets and bit-field helpers for the R-Car MIPI DSI host/bridge block.

## Important APIs and Data Structures
There are no functions or structs. Register groups cover link status, command TX/RX, video mode setup, PPI lane state, low-power/config/dot/video clocks, PHY setup, PLL control, and PHY test interface access. Field helpers use `GENMASK_U32()`, `FIELD_PREP()`, and `BIT_U32()`.

## Control Flow
No executable flow exists. `rcar_mipi_dsi.c` composes these fields into MMIO writes and poll masks during PHY startup, video timing setup, command transfer, response parsing, and shutdown.

## Dependencies
The header expects Linux bitfield and bit helper macros to be available from including code. It is specific to the R-Car DSI register layout used by V3U/V4H-like hardware.

## Integration Points
The DSI driver uses the constants for `TXVM*` video programming, `PPI*` lane status, `CLOCKSET*` PLL programming, `PHTW/PHTR/PHTC` PHY test access, and command/response packet registers.

## Risks
Command and response payload registers expose only 16 bytes in register mode; callers must use the implementation limits. V3U and V4H share this map but encode VCLK divider fields differently, so both `VCLKSET_DIV_V3U()` and `VCLKSET_DIV_V4H()` must be used by the correct model path.

## Test and Build Signals
Compile coverage comes from the DSI driver. Runtime signals are successful PLL lock, PPI stop-state detection, command transfer completion, valid response parsing, and video timing register programming.
