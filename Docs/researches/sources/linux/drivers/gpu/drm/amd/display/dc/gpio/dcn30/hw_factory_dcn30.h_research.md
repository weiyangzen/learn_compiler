# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.h

## Purpose
Declares the DCN 3.0 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn30_init(struct hw_factory *factory)`.

## Control Flow
There is no executable logic.

## Dependencies
No includes; expects prior declaration of `struct hw_factory`.

## Integration Points
Used by top-level factory dispatch for many DCN 3.x versions.

## Risks
Because many versions dispatch here, prototype breakage has broad build impact.

## Test/Build Signals
Successful DCN 3.x display builds validate this header.
