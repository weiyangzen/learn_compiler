# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.h

## Purpose
Declares the DCE 6.0 hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dce60_init(struct hw_factory *factory)` with no local structs.

## Control Flow
No executable flow is present.

## Dependencies
The header relies on callers already declaring `struct hw_factory`.

## Integration Points
Included by the top-level factory selector under the SI build path and implemented by `hw_factory_dce60.c`.

## Risks
Because the DCE 6 selector is configuration-gated, stale prototypes may only be caught in SI-enabled builds.

## Test/Build Signals
SI-enabled kernel/display builds are the primary validation signal.
