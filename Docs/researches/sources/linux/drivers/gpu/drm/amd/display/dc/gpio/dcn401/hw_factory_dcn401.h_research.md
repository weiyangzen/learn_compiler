# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.h

## Purpose
Declares the DCN 4.01 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn401_init(struct hw_factory *factory)`.

## Control Flow
No runtime logic exists.

## Dependencies
No includes are present; the including unit must have `struct hw_factory`.

## Integration Points
Used by top-level factory dispatch for DCN 4.01.

## Risks
Version-specific declarations can be missed if DCN4.01 builds are not covered.

## Test/Build Signals
DCN4.01 build coverage validates this header.
