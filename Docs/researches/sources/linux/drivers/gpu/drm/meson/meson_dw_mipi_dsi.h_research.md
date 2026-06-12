# Research: sources/linux/drivers/gpu/drm/meson/meson_dw_mipi_dsi.h

## Purpose

This header defines Meson MIPI DSI TOP register offsets and bit fields used by the DSI host wrapper. It covers software reset, TOP clock gates, DPI/VENC color configuration, suspend/measurement/status registers, interrupt status/control, and memory power-down.

## Important APIs/Data Structures

There are no callable APIs. The main macro groups are:

- `MIPI_DSI_TOP_SW_RESET` with reset bits for DWC, interrupt, DPI, and timing sub-blocks.
- `MIPI_DSI_TOP_CLK_CNTL` with system and pixel clock enables.
- `MIPI_DSI_TOP_CNTL` and field masks for DPI color mode, VENC input color mode, component ordering, polarity inversion, and DPI shutdown/color-mode sideband signals.
- `VENC_IN_COLOR_*` and `DPI_COLOR_*` enumerations used to translate MIPI DSI formats into TOP register values.
- `MIPI_DSI_TOP_INTR_CNTL_STAT` and `MIPI_DSI_TOP_MEM_PD` for interrupt and memory control.

## Control Flow

The header supports `meson_dw_mipi_dsi_hw_init`, which asserts and releases reset bits, enables TOP clocks, and powers memory. It also supports `dw_mipi_dsi_phy_init`, which writes `MIPI_DSI_TOP_CNTL` using `FIELD_PREP()` to select RGB888 or RGB666 DPI output and matching VENC data width before D-PHY configuration.

## Dependencies

The macros assume Linux bit helpers such as `BIT()` and `GENMASK()` are visible from the including C file. They are hardware-specific offsets inside the DSI controller MMIO range mapped by `meson_dw_mipi_dsi.c`.

## Integration Points

The definitions are consumed by the Meson DW MIPI DSI platform driver and must align with the generic DSI host's expected DPI output. They also coordinate with `meson_venc.h` concepts because the TOP block declares the data width sent from VENC/ENCL into the DSI controller.

## Risks

Reset-bit comments use active/reset naming that can be confusing: the implementation writes the reset mask and then writes zero to release. Incorrect color-mode/component mapping would scramble panel colors. Several documented registers are not used by the current driver, so future interrupt, suspend, or measurement support must confirm bit positions against hardware revisions.

## Test/Build Signals

Compile-time use is visible through `meson_dw_mipi_dsi.c`. Runtime signals include successful TOP reset release, enabled sys/pixel clocks, valid RGB666/RGB888 panel output, and absence of DSI host stalls during mode enable.
