# Research: sources/linux/drivers/gpu/drm/ast/ast_vbios.c

## Purpose
`ast_vbios.c` provides AST VBIOS-style enhanced timing tables and a mode-selection helper that maps DRM display modes to supported AST hardware timing entries.

## Important APIs/Data Structures
The file defines static `struct ast_vbios_enhtable` arrays for common 4:3, 16:9, and 16:10 resolutions, grouped into `res_table`, `res_table_wsxga_p`, `res_table_fullhd`, and `res_table_wuxga`. The exported API is `ast_vbios_find_mode()`.

## Control Flow
`ast_vbios_find_mode_table()` picks a resolution table based on `ast->support_wuxga`, `support_fullhd`, and `support_wsxga_p`, falling back to base modes. `ast_vbios_find_mode()` computes requested refresh, skips entries whose sync polarity conflicts with the DRM mode, and selects the highest table refresh not exceeding the requested refresh.

## Dependencies
It depends on `ast_drv.h`, `ast_vbios.h`, and DRM display mode fields plus `drm_mode_vrefresh()`.

## Integration Points
CRTC mode programming consumes the returned timing entry for totals, porch/sync lengths, clock indexes, flags, refresh indexes, and mode IDs. Device capability flags gate widescreen/full-HD/WUXGA exposure.

## Risks
The selection algorithm never chooses a mode above the requested refresh, so unusual refresh requests may pick a lower entry or no entry. Capability flags must be accurate, or unsupported high-resolution timings may be exposed or valid timings hidden.

## Test/Build Signals
Build validates table structure and `AST_VBIOS_INVALID_MODE` handling. Runtime signals are successful modeset for listed resolutions, correct sync polarity filtering, and expected fallback when EDID asks for unsupported refreshes.
