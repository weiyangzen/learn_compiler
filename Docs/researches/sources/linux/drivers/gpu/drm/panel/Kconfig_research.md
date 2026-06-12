# Research: sources/linux/drivers/gpu/drm/panel/Kconfig

## Purpose
Defines Kconfig symbols for the DRM panel framework and individual DRM panel drivers, including the panel drivers listed in this work item.

## Important APIs/data structures
- `config DRM_PANEL` is the base boolean framework symbol depending on `DRM`.
- The `Display Panels` menu depends on both `DRM` and `DRM_PANEL`.
- Listed symbols map individual panel drivers to their build dependencies, including `DRM_PANEL_ABT_Y030XX067A`, `DRM_PANEL_ARM_VERSATILE`, `DRM_PANEL_ASUS_Z00T_TM5P5_NT35596`, `DRM_PANEL_AUO_A030JTN01`, `DRM_PANEL_BOE_BF060Y8M_AJ0`, `DRM_PANEL_BOE_HIMAX8279D`, `DRM_PANEL_BOE_TD4320`, `DRM_PANEL_BOE_TH101MB31UIG002_28A`, `DRM_PANEL_BOE_TV101WUM_NL6`, and `DRM_PANEL_BOE_TV101WUM_LL2`.
- Dependencies encode required buses and subsystems such as OF, SPI, REGMAP_SPI, DRM_MIPI_DSI, BACKLIGHT_CLASS_DEVICE, MFD_SYSCON, and VIDEOMODE_HELPERS.

## Control flow
Kconfig has declarative selection flow. Enabling a panel symbol pulls or requires supporting infrastructure, and `Makefile` entries then compile the matching object when the symbol is enabled as built-in or module.

## Dependencies
The file depends on the Linux Kconfig language and mirrors capabilities required by driver source files: SPI/regmap panels select `REGMAP_SPI`, DSI panels depend on `DRM_MIPI_DSI`, phone/tablet panels often require backlight support, and the ARM Versatile panel requires syscon/MFD support.

## Integration points
The panel `Makefile` consumes these symbols through `obj-$(CONFIG_...)` assignments. Device tree compatibles in the C drivers determine runtime binding after the selected module is built. The base `DRM_PANEL` symbol gates the menu and framework availability.

## Risks
Symbol-to-file mismatches can silently omit a driver from builds or compile a file without required subsystem support. Dependency omissions surface as build failures when optional APIs are unavailable. Help text must stay aligned with compatibles and supported hardware.

## Test/build signals
Validation comes from `make menuconfig` visibility, allmodconfig/allyesconfig builds, and targeted builds with each listed panel symbol set to `m` or `y`. Kconfig warnings or unresolved symbols would indicate dependency drift.
