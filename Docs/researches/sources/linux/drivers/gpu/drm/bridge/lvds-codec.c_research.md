# Research: sources/linux/drivers/gpu/drm/bridge/lvds-codec.c

## Purpose
This file implements a generic DRM bridge for simple LVDS encoder and decoder chips. It does not program complex registers; it wraps panel/bridge attachment, power supply control, optional powerdown GPIO, connector typing, LVDS data mapping, input bus format negotiation, and optional pixel-clock sample-edge timing.

## Important APIs/Data Structures
- `struct lvds_codec` stores device, DRM bridge, downstream panel bridge, bridge timings, power regulator, optional powerdown GPIO, connector type, and bus format.
- `lvds_codec_match` maps `lvds-decoder` to DPI output and `lvds-encoder` plus `thine,thc63lvdm83d` to LVDS output.
- Bridge funcs implement attach, enable, disable, atomic bridge state helpers, and `atomic_get_input_bus_fmts`.
- `drm_of_lvds_get_data_mapping()` is used for decoder-side LVDS data-mapping properties.

## Control Flow
Probe allocates a managed bridge, reads connector type from match data, gets the `power` supply, gets optional `powerdown` GPIO initially asserted, finds the panel node at graph port 1 endpoint 0, wraps the panel in a typed panel bridge, determines bus format from LVDS data mapping or defaults encoder input to RGB888, optionally reads `pclk-sample`, assigns bridge OF node/timings, and registers the bridge.

Attach forwards the encoder to the panel bridge. Enable turns on the regulator and deasserts powerdown. Disable asserts powerdown and disables the regulator. Bus format negotiation returns the configured single input format.

## Dependencies
- Kernel subsystems: platform driver, regulator, GPIO, OF graph, DRM bridge, DRM panel bridge, DRM OF LVDS helpers, media bus formats.
- Device tree requires a downstream panel on graph port 1.
- Kconfig symbol is `CONFIG_DRM_LVDS_CODEC`; Makefile target is `lvds-codec.o`.

## Integration Points
- Upstream bridge/display controller finds this bridge by its own DT node.
- Downstream panel is wrapped with `devm_drm_panel_bridge_add_typed()`.
- Bridge timings expose input bus flags for LVDS encoder sample edge when `pclk-sample` exists.

## Risks
- Missing `data-mapping` on decoder configurations only warns and may leave `bus_format` zero.
- The driver assumes no register-level configuration is needed; chips with straps or sideband controls outside regulator/GPIO are not covered.
- Enable failures after regulator enable only log and return void, so atomic enable cannot fail the commit.

## Test/Build Signals
- Build with `CONFIG_DRM_LVDS_CODEC`, DRM panel bridge, regulator, GPIO, OF graph, and media bus format definitions.
- Probe validation should cover encoder/decoder compatible strings, absent panel deferral, invalid data mapping, missing supply, optional powerdown GPIO, and `pclk-sample` edge behavior.
