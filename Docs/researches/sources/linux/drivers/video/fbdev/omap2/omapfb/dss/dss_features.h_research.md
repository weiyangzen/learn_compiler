# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dss_features.h

## Purpose
This header declares the OMAP DSS feature-query interface and the enums used to identify feature flags, hardware register fields, and numeric parameter ranges. It lets DSS clients ask what the active SoC supports without embedding SoC version checks throughout the subsystem.

## Important APIs/Data Structures
Constants define maximum counts for managers, overlays, LCD managers, and DSI instances. `enum dss_feat_id` names boolean capabilities and quirks such as LCD clock source support, DSI PLL bugs, HDMI audio behavior, FIFO merge, MFLAG, and DSI PHY DCC. `enum dss_feat_reg_field` names SoC-varying bitfields. `enum dss_range_param` names numeric limits such as DSS fck, DSI fck, LP divider, downscale, and line width.

The declared APIs include min/max parameter queries, overlay capability and color support queries, clock source names, buffer/burst units, rotation support, feature presence, register field lookup, feature initialization, and supported display/output masks.

## Control Flow
The header has no executable control flow. Callers first rely on subsystem initialization to call `dss_features_init(version)`, then use the query functions to choose clock rates, register fields, supported outputs, pixel formats, scaling paths, and workarounds.

## Dependencies
The declarations depend on public omapfb DSS enums such as `omap_plane`, `omap_color_mode`, `omap_dss_rotation_type`, `omap_channel`, `omap_display_type`, and `omap_dss_output_id`, and on private clock-source enum definitions from `dss.h` in implementation users.

## Integration Points
`dss_features.c` implements this interface. `dss.c`, `dpi.c`, `dsi.c`, HDMI paths, overlays, and managers use these queries to avoid duplicating SoC-specific tables. The header is the stable private boundary between the capability database and hardware-programming code.

## Risks
Adding enum values requires updating the table arrays in `dss_features.c`; missing entries can silently return zero-like capabilities. Feature flags mix true capabilities and hardware workarounds, so names must remain precise to avoid using a workaround as a generic capability. Since the maximum constants bound static arrays elsewhere, increasing hardware counts without revisiting users can truncate state.

## Test and Build Signals
Compile all DSS users after enum or prototype changes. Validate that every enum used as a table index has corresponding entries in the selected feature tables, and that configurations with DSI, DPI, HDMI, overlays, and managers enabled still agree on maximum counts and feature flag names.
