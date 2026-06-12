# Research: sources/linux/drivers/gpu/drm/bridge/th1520-dw-hdmi.c

## Purpose

`th1520-dw-hdmi.c` is a platform glue driver that adapts the generic Synopsys DesignWare HDMI bridge to the T-Head TH1520 HDMI controller and PHY. It supplies platform-specific PHY programming tables, pixel-clock validation, clocks, resets, and `dw_hdmi_plat_data` before delegating most HDMI behavior to the shared `dw_hdmi` core.

## Important APIs and Data Structures

- `struct th1520_hdmi_phy_params` stores maximum pixel clock and the PHY register values needed for each supported clock range.
- `th1520_hdmi_phy_params[]` is an ordered clock table up to 594 MHz.
- `struct th1520_hdmi` embeds `dw_hdmi_plat_data`, tracks the returned `struct dw_hdmi *`, and owns the pixel clock plus main/APB reset controls.
- `th1520_hdmi_mode_valid()` rejects modes above 594 MHz.
- `th1520_hdmi_phy_configure()` selects the first PHY table entry whose maximum pixel clock covers the requested clock and writes registers through `dw_hdmi_phy_i2c_write()`.

## Control Flow

Probe allocates `struct th1520_hdmi`, enables the `pix` clock, deasserts `main` and `apb` resets, fills `dw_hdmi_plat_data` with output port 1, mode validation callback, PHY configuration callback, and private data, then calls `dw_hdmi_probe()`. Remove retrieves driver data and calls `dw_hdmi_remove()`.

## Dependencies

The driver depends on the generic DesignWare HDMI bridge API, platform devices, clocks, reset controls, module/OF matching, and DRM mode definitions. It assumes the underlying DW HDMI core will provide connector/bridge behavior, HPD/EDID handling, and common HDMI setup.

## Integration Points

This file is glue between TH1520 device tree compatible `thead,th1520-dw-hdmi` and the shared `dw_hdmi` subsystem. Platform data routes output port 1 and provides the TH1520-specific PHY register table. The `pix` clock and reset lines are acquired by name and must match device tree bindings for probe to succeed.

## Risks

The PHY configuration table is range-based; incorrect ordering or missing clock ranges can program unsuitable analog values. The mode validator only checks the 594 MHz maximum, so finer-grained PHY or SoC limits are not represented here. Probe has a suspicious error check after `dw_hdmi_probe()`: it tests `IS_ERR(hdmi)` rather than `IS_ERR(hdmi->dw_hdmi)`, which could miss a failed DW HDMI probe. Remove stores a `struct th1520_hdmi *` in platform data but retrieves it as `struct dw_hdmi *`, so the removal path appears type-inconsistent in this source.

## Test and Build Signals

Build should cover platform driver, clock, reset, DRM mode, and `drm/bridge/dw_hdmi.h` support. Runtime signals include successful acquisition of `pix`, `main`, and `apb`, successful `dw_hdmi_probe()`, mode rejection above 594 MHz, and correct PHY register writes for common HDMI pixel clocks such as 74.25 MHz, 148.5 MHz, 297 MHz, and 594 MHz.
