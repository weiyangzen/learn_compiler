# Research: sources/linux/drivers/gpu/drm/xe/xe_rtp_types.h

## Purpose
Defines the runtime structures and enums backing RTP rules, actions, entries, and processing contexts.

## Important APIs/Data Structures
- `struct xe_rtp_action` stores target register, clear/set/read masks, and action flags.
- `struct xe_rtp_rule` stores match type and associated platform/version/step/engine/function predicate data.
- `struct xe_rtp_entry_sr` and `struct xe_rtp_entry` represent action and rule-only table rows.
- `struct xe_rtp_process_ctx` records whether processing is device-, GT-, or engine-scoped and optional active-entry tracking.

## Control Flow
No executable code is present; `xe_rtp.c` interprets these structures.

## Dependencies
Includes Linux types and Xe register definitions. Forward-declares device, GT, and hardware engine.

## Integration Points
Used by `xe_rtp.h` macros, RTP processing, whitelist entries, and workaround tables.

## Risks
The union fields in `xe_rtp_rule` must match `match_type`; incorrect initializer macros could make the processor read the wrong field.

## Test/Build Signals
Compiler type checking of RTP tables and KUnit processing tests validate these definitions.
