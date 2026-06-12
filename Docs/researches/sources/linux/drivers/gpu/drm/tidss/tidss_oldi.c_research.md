# Research: sources/linux/drivers/gpu/drm/tidss/tidss_oldi.c

## Purpose
Implements the newer TIDSS OLDI bridge for LVDS-style output. It parses OLDI transmitter nodes, validates link topology, controls OLDI serial clocks and power, translates bus formats, and configures DISPC OLDI output around bridge enable/disable.

## Important APIs/Data Structures
Public APIs are `tidss_oldi_init` and `tidss_oldi_deinit`. Private `struct tidss_oldi` stores bridge state, downstream bridge, link mode, bus format, OLDI instance, companion instance, parent VP, serial clock, and IO control regmap. `oldi_bus_formats` maps output LVDS formats to DSS input formats and register modes.

## Control Flow
Init walks `oldi-transmitters`, finds connected parent VP and downstream bridge, determines single/dual/clone topology, rejects unsupported clone and invalid pairings, allocates a bridge, obtains regmap and serial clock, marks the VP as externally clocked, and registers the bridge. Atomic pre-enable configures DISPC OLDI, sets serial clock to seven times pixel clock, and powers TX IO; post-disable powers down, sets idle clock, and clears OLDI config.

## Dependencies
Uses OF graph, regmap/syscon, clocks, media bus formats, DRM bridge/OF helpers, and local DISPC register/config APIs.

## Integration Points
Initialized from `tidss_drv.c` before KMS discovery so `drm_of_find_panel_or_bridge` can see OLDI bridge nodes. It calls `tidss_configure_oldi` and `tidss_disable_oldi` in DISPC.

## Risks
Device tree topology is complex: companion links, pixel ordering, and secondary nodes must be consistent. Clone mode is explicitly rejected. External VP clock marking affects DISPC pixel-clock checks.

## Test/Build Signals
Expected signals are successful bridge registration, serial clock lookup, syscon lookup, accepted bus format, and no OLDI reset timeout during atomic pre-enable.
