# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.h

## Purpose
Declares the DCN 2.0 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn20_init(struct hw_factory *factory)`.

## Control Flow
No executable flow exists in the header.

## Dependencies
No includes; callers must already declare `struct hw_factory`.

## Integration Points
Used by the top-level factory selector for DCN 2.0.

## Risks
A declaration mismatch would affect DCN 2.0 factory dispatch.

## Test/Build Signals
DCN 2.0 build coverage verifies the header contract.
