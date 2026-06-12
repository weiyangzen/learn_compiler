# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.h

## Purpose
Declares the DCN 1.0 hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn10_init(struct hw_factory *factory)`.

## Control Flow
No runtime behavior is present.

## Dependencies
No includes are used; consumers provide the factory type declaration.

## Integration Points
Used by top-level factory dispatch for DCN 1.0 and implemented by `hw_factory_dcn10.c`.

## Risks
Header minimalism means bad include ordering can cause incomplete type errors.

## Test/Build Signals
Successful DCN 1.x factory dispatch compilation is the main signal.
