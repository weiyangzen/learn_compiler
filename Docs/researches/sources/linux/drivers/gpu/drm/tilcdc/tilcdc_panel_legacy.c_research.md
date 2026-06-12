# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_panel_legacy.c

## Purpose
Provides early-boot compatibility for deprecated `ti,tilcdc,panel` device-tree nodes by applying an embedded overlay and copying legacy panel properties into a standard panel-dpi-style node.

## Important APIs/Data Structures
Uses embedded symbols `__dtbo_tilcdc_panel_legacy_begin/end`, OF changesets, and two match tables for legacy panel and tilcdc controller nodes. Helpers update properties and copy selected timing/panel-info data.

## Control Flow
`tilcdc_panel_legacy_init` finds an available LCDC and legacy panel. It applies the embedded DT overlay, finds the new `tilcdc-panel-dpi` node, copies panel properties except compatible, creates a `panel-timing` node from the native display timing, converts `invert-pxl-clk` and `sync-edge` into active clock properties, and removes the old compatible. On failure after overlay, it removes the overlay.

## Dependencies
Depends on OF, OF FDT overlays, kernel allocation helpers, and the generated dtbo object built by the Makefile.

## Integration Points
Runs as `subsys_initcall`, before normal device probing, so tilcdc can bind to modern panel/bridge infrastructure while preserving old DTBs.

## Risks
Live DT mutation is sensitive to property allocation ownership and error cleanup. Missing display timings or panel-info returns errors. Only two legacy timing flags are translated.

## Test/Build Signals
Build requires embedded dtbo symbols. Runtime signs are successful overlay application and normal tilcdc panel probing on old DTBs.
