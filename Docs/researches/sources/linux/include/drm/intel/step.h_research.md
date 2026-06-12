# Research: sources/linux/include/drm/intel/step.h

## Purpose
Defines the shared Intel hardware stepping enumeration and name-list macro used to represent product revisions.

## Important APIs/Data Structures
`STEP_NAME_LIST(func)` is the authoritative ordered list from A0 through multiple letter/number steppings plus `future`. `enum intel_step` is generated from that list using `STEP_ENUM_VAL`.

## Control Flow
There is no executable flow. Code uses `enum intel_step` values to compare or switch on hardware revisions, while other consumers can reuse the name list for strings or tables.

## Dependencies
Depends only on the preprocessor and enum support.

## Integration Points
Integrates platform detection with generation-specific workarounds, feature gating, and diagnostic reporting that need a common stepping vocabulary.

## Risks
Ordering is semantically important for comparisons. Inserting, removing, or renaming entries can break table indexing or stepping comparisons across drivers.

## Test/Build Signals
Build signals are enum/table consistency when consumers expand `STEP_NAME_LIST`. Runtime signals include correct workaround selection for detected steppings.
