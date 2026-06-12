# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.h

## Purpose
Declares the DCN 4.2 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn42_init(struct hw_factory *factory)`.

## Control Flow
There is no runtime flow in this header.

## Dependencies
No includes; callers must have `struct hw_factory` in scope.

## Integration Points
Used by top-level factory dispatch for DCN 4.2.

## Risks
DCN4.2-specific build coverage is required to catch drift.

## Test/Build Signals
Successful DCN4.2 factory compilation validates the declaration.
