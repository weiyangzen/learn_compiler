# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.h

## Purpose
Declares the eDP/internal panel-control API for panel mode, backlight, power sequencing, PSR, Replay, ILR optimization, SmartMux, ALPM, and ASSR operations.

## Important APIs/Data Structures
- Panel mode declarations: `dp_get_panel_mode()` and `dp_set_panel_mode()`.
- Backlight declarations cover AUX nits, PWM, enable, default brightness, and target/current queries.
- PSR declarations expose setup, allow-active, state, residency, sink vtotal, and ALPM control.
- Replay declarations expose setup, allow-active, state, commands, coasting vtotal, power options, and residency.
- Power/readiness declarations expose T7/T9/T12 and panel power helpers.

## Control Flow
This header contains declarations only. It groups a broad set of panel-facing operations behind one include for link and display-management code.

## Dependencies
- Includes `link_service.h`, which supplies `struct dc_link`, stream, timing, PSR/Replay, and panel-control related types.

## Integration Points
- Used by link protocol code, display power management, and feature enablement paths that need eDP panel services.
- Provides firmware-facing declarations for PSR and Replay feature plumbing.

## Risks
- The API surface is large and mixes independent concerns, making it easy for consumers to depend on more panel-control internals than necessary.
- Several functions return boolean status while underlying DPCD/firmware operations can fail in more specific ways.

## Test/Build Signals
- Compile-time coverage checks signatures across the eDP stack.
- Runtime validation must exercise panel power, brightness, PSR, Replay, and ASSR paths on actual supported panels.
