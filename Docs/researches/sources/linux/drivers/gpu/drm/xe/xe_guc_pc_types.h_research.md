# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_pc_types.h

## Purpose
Defines `struct xe_guc_pc`, the state container for GuC Power Conservation and SLPC frequency management.

## Important APIs/Data Structures
- `bo` is the GGTT shared data buffer used by GuC PC.
- `flush_freq_limit` marks an active temporary max-frequency limit.
- `rp0_freq` and `rpn_freq` cache fused max/min hardware frequencies.
- `user_requested_min` and `user_requested_max` preserve user choices across restarts.
- `stashed_min_freq` and `stashed_max_freq` store temporary caps/restoration values.
- `freq_lock` protects frequency state and SLPC min/max operations.
- `freq_ready` gates frequency operations during reset/start transitions.
- `power_profile` caches the selected SLPC profile.

## Control Flow
The header has no executable flow, but the field set models the implementation flow: shared data allocation, frequency initialization, readiness gating, user override replay, temporary workaround capping, and cleanup restoration.

## Dependencies
Includes Linux mutex and type definitions. It forward-references `struct xe_bo` by pointer.

## Integration Points
Embedded in `struct xe_guc`. Accessed through functions in `xe_guc_pc.c` by GuC init, GT idle, PMU, debugfs, and workaround paths.

## Risks
Frequency state is mutable from several runtime paths; all min/max state transitions must use `freq_lock` and respect `freq_ready`. Stashed and user-requested values have different meanings, so confusing them can break restoration after caps or reloads.

## Test/Build Signals
Compile-time struct availability is basic validation. Runtime validation comes from concurrent frequency changes, reset/restart behavior, and flush-frequency-limit apply/remove tests.
