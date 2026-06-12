# Research: sources/linux/drivers/gpu/drm/xe/xe_step.c

## Purpose
Maps PCI revision IDs and GMD_ID revision fields into symbolic Xe platform, graphics, media, and basedie stepping values.

## Important APIs/Data Structures
Exports `xe_step_platform_get()`, `xe_step_pre_gmdid_get()`, `xe_step_gmdid_get()`, and `xe_step_name()`. Static revision tables cover TGL, DG1, ADL variants, DG2 subplatforms, and PVC basedie/revid splits.

## Control Flow
Platform stepping is currently populated for selected platforms. Pre-GMDID stepping chooses a revision table by platform/subplatform, handles PVC bitfield splits, falls forward through unknown gaps, and uses `STEP_FUTURE` when beyond known tables. GMDID stepping maps register revision fields directly to `STEP_A0 + revid` and clamps future values.

## Dependencies
Depends on DRM logging, KUnit visibility, bitfield helpers, Xe platform/subplatform identifiers, and step type definitions.

## Integration Points
Called during device info discovery so workaround and feature checks can compare symbolic steppings.

## Risks
Unknown revisions are guessed by using the next table entry or future stepping; this is safer than zero but can misclassify hardware if tables are incomplete or non-monotonic.

## Test/Build Signals
KUnit can use the exported `xe_step_name()`. Runtime signals include warnings for unknown revid/baseid and correct workaround behavior on known revisions.
