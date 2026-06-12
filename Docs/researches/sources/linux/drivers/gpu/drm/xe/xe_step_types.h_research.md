# Research: sources/linux/drivers/gpu/drm/xe/xe_step_types.h

## Purpose
Defines symbolic stepping values and the structure used to store platform/IP stepping information.

## Important APIs/Data Structures
`struct xe_step_info` stores platform, graphics, media, and basedie steps. `STEP_NAME_LIST()` enumerates four minor steps for each major letter A through J, and `enum xe_step` adds `STEP_NONE`, `STEP_FUTURE`, and `STEP_FOREVER`.

## Control Flow
Mapping code fills `xe_step_info` fields using these enum values; name conversion expands the same list to keep strings aligned with enum members.

## Dependencies
Uses Linux integer types only.

## Integration Points
Included by step mapping and any code that stores or compares hardware stepping values.

## Risks
Enum ordering is semantically important because GMD_ID conversion assumes four minor values per major step and contiguous ordering from `STEP_A0`.

## Test/Build Signals
Build catches type availability. Tests should verify enum-to-name and GMD_ID conversions for edge values including `STEP_FUTURE`.
