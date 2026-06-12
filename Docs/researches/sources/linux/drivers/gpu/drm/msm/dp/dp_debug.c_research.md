# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_debug.c

## Purpose
`dp_debug.c` implements DP debugfs support when `CONFIG_DEBUG_FS` is enabled. It exposes link, panel, mode, PHY, and compliance-test information and provides a debugfs control for toggling DP video compliance testing.

## Important APIs/Data Structures
The private `struct msm_dp_debug_private` stores pointers to link, panel, and connector state. `msm_dp_debug_show()` prints general DP status. `msm_dp_test_data_show()`, `msm_dp_test_type_show()`, and `msm_dp_test_active_show/write()` implement compliance-test debugfs files. `msm_dp_debug_init()` allocates the private object and creates `dp_debug`, and for non-eDP connectors also creates `dp_test_active`, `dp_test_data`, and `dp_test_type`.

## Control Flow
Debug init validates inputs, allocates state, stores link and panel pointers, and creates debugfs files. Reading `dp_debug` formats panel link info, mode timings, active polarity, refresh, pixel clock, bpp, sink request, active link params, and PHY levels. Reading test files reports compliance video parameters only when the connector is connected. Writing `dp_test_active` copies a user string, parses an integer, and sets `panel->video_test` only for connected connectors and only true for value `1`.

## Dependencies
The file is compiled only with `CONFIG_DEBUG_FS`. It depends on Linux debugfs, DRM connector/file/seq helpers, DP AUX/CTRL/debug/display headers, DP link helpers for bpc conversion, and DRM mode helpers.

## Integration Points
DP connector setup calls `msm_dp_debug_init()` with the connector debugfs root. Compliance test state written through debugfs feeds `panel->video_test` and link test data used elsewhere in the DP stack.

## Risks
The private structure includes a connector pointer, but `msm_dp_debug_init()` stores link and panel and does not assign `debug->connector` in the shown code; test debugfs reads/writes dereference it and would fail unless this is fixed elsewhere. The created `dp_test_active` mode is `0444` even though write operations are provided, so users may not be able to write through normal permissions. Debugfs files do not check allocation return values from `debugfs_create_file()`.

## Test/Build Signals
Build coverage requires `CONFIG_DEBUG_FS=y` and all DP link/panel helper prototypes. Runtime signals include readable `dp_debug`, correct test data only when connected, successful toggling of `panel->video_test`, and absence of null connector dereferences.
