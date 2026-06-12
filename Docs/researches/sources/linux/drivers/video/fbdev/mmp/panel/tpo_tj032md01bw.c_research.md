# Research: sources/linux/drivers/video/fbdev/mmp/panel/tpo_tj032md01bw.c

## Purpose

`tpo_tj032md01bw.c` is an SPI panel driver for the TPO TJ032MD01BW HVGA active panel. It registers an MMP panel, provides its fixed display mode, and sends SPI command sequences for power-on initialization and power-off.

## Important APIs/Data Structures

`init[]` and `poweroff[]` are 16-bit SPI command tables. `struct tpohvga_plat_data` stores the platform power callback and SPI device. `mmp_modes_tpohvga[]` provides one 320x480 RGB565 mode. `panel_tpohvga` supplies `get_modelist` and `set_onoff` callbacks to the MMP core.

## Control Flow

`module_spi_driver()` registers a driver named `tpo-hvga`. Probe requires `struct mmp_mach_panel_info` platform data, sets `bits_per_word` to 16, calls `spi_setup()`, allocates private panel data, fills the global `panel_tpohvga`, and registers it with `mmp_register_panel()`. Power-on calls the platform on/off hook, then writes the init table; power-off writes the poweroff table, then disables platform power.

## Dependencies

The file depends on Linux SPI core, platform data from `video/mmp_disp.h`, MMP panel registration APIs, and a platform-provided `plat_set_onoff` callback.

## Integration Points

It attaches to the MMP path named by `mi->plat_path_name`. The MMP controller powers it through the panel `set_onoff` callback when a path is enabled or disabled, and `mmpfb.c` consumes its modelist through the path.

## Risks

The global `panel_tpohvga` and allocated platform data make multiple panel instances unsafe. There is no remove callback to unregister the panel or free `plat_data`. Probe does not validate `mi->plat_set_onoff` before using it. SPI write failures are warnings after the platform power state has already changed.

## Test/Build Signals

Build signals require `CONFIG_MMP_PANEL_TPOHVGA` and SPI support. Runtime signals include SPI setup at 16 bits per word, panel registration, path connection logs, successful init command transfer, and visible 320x480 RGB565 output.
