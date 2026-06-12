# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/link_service.h

## Purpose
`link_service.h` defines the private DC link-service function table. It is the only intended entry point from DC code into the link component and intentionally prevents DM from depending on link internals.

## Important APIs/Data Structures
`link_create_link_service` and `link_destroy_link_service` allocate the service. `link_init_data` and `ddc_service_init_data` provide construction data for links and DDC services. `struct link_service` groups callbacks for factory/destroy, detection, HPD, remote sinks, resource maps, timing validation, DP bandwidth and tunnel validation, DPMS, MST payload adjustments, DSC, DDC/AUX, retimers, DP capabilities, DPIA/PHY controls, HPD RX IRQ handling, eDP panel controls, PSR, Replay/PR, automated DP tests, preferred link/training settings, and DP trace telemetry.

## Control Flow
DC code creates the service, then routes all link operations through this table. Detection populates sink/link state, validation checks timing and bandwidth, DPMS powers streams on/off, DDC/AUX reads sink data, IRQ handlers process HPD RX data, and panel-control callbacks manage eDP power/backlight/PSR/Replay.

## Dependencies
It includes `core_types.h`, exposing private DC types such as `dc_link`, `dc_state`, `pipe_ctx`, streams, sinks, DDC, link resources, and protocol-specific structs.

## Integration Points
This is the facade between DC exports and the internal link component. The file comments require new link functions to be declared here, implemented in the relevant link source, assigned in `link_factory.c`, and kept out of DM-facing headers.

## Risks
The table is broad and tightly coupled to DC private types. Adding narrowly scoped callbacks can leak link internals into callers and duplicate behavior across DMs. Many callbacks are protocol- and feature-specific, so nullability and feature support must be understood by callers.

## Test/Build Signals
Build signals include link factory initializer completeness and caller prototype compatibility. Runtime signals include link detection, HPD, DDC/AUX, DPMS, MST/DSC, eDP power/backlight, PSR/Replay/PR, DP tests, and DP trace behavior.
