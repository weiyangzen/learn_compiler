# Research: sources/linux/drivers/gpu/drm/tilcdc/Kconfig

## Purpose
Defines kernel configuration options for the TI LCDC DRM driver and its legacy panel device-tree compatibility helper.

## Important APIs/Data Structures
`config DRM_TILCDC` is a tristate depending on `DRM`, `OF`, and `ARM`; it selects DRM client, KMS, GEM DMA, bridge, display helper, bridge connector, panel bridge, videomode, and backlight support. `config DRM_TILCDC_PANEL_LEGACY` is a bool that depends on TILCDC, OF, backlight, and PM and selects OF overlay and simple panel support.

## Control Flow
Kconfig controls whether the driver and compatibility helper are compiled. The legacy option defaults to yes when dependencies are present.

## Dependencies
Build-time dependencies are expressed directly through `depends on` and `select` statements.

## Integration Points
Consumed by the tilcdc Makefile and wider DRM build system. The legacy option builds `tilcdc_panel_legacy` and its overlay object.

## Risks
The legacy option modifies live device tree at early boot, so enabling it has runtime behavior beyond simple driver compilation. Missing selected helpers would break probe or panel bridging.

## Test/Build Signals
Signals include successful Kconfig resolution for ARM/OF DRM builds and correct module/object inclusion for selected options.
