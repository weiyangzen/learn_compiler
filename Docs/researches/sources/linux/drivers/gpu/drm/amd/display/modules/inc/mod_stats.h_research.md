# Research: sources/linux/drivers/gpu/drm/amd/display/modules/inc/mod_stats.h

## Purpose
This header declares a lightweight display statistics module interface for collecting, dumping, resetting, and updating display-related timing/events.

## Important APIs/Data Structures
- `struct mod_stats`, `struct mod_stats_caps`, and `struct mod_stats_init_params` define the module handle, capability placeholder, and initialization inputs.
- Public APIs include create/destroy, init, dump, reset, event update, flip update, vupdate update, and FreeSync update.
- `mod_stats_update_freesync()` accepts vtotal bounds, event triggers, LFC midpoint, inserted frame count, and inserted-frame duration.

## Control Flow
The header defines no implementation. Expected flow is create, initialize, update stats from display events, optionally dump/reset data, then destroy.

## Dependencies
It includes `dm_services.h` and references `struct dc`. Timestamp APIs use nanoseconds for flip/vupdate and several unsigned integer fields for FreeSync metadata.

## Integration Points
Consumers in display manager or DC event paths can report string events, flips, vupdates, and FreeSync behavior to a stats backend.

## Risks
This interface uses raw event string pointer/length pairs and timestamp units that implementations must handle consistently. Dummy structs indicate a minimal or placeholder API surface, so users should not assume rich capability reporting from this header alone.

## Test/Build Signals
Build signals are successful compilation of stats users. Runtime validation should verify event strings, flip/vupdate timestamps, reset behavior, and FreeSync stats accounting in the implementation.
