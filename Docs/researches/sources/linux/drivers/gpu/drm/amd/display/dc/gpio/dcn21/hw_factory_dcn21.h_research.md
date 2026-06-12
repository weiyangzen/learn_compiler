# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.h

## Purpose
Declares the DCN 2.1 GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn21_init(struct hw_factory *factory)`.

## Control Flow
No executable logic is present.

## Dependencies
The file has no includes and expects `struct hw_factory` to be known by callers.

## Integration Points
Used by the top-level hardware factory version selector.

## Risks
Declaration drift would break DCN 2.1 factory dispatch at compile time.

## Test/Build Signals
Successful DCN 2.1 build coverage is the main signal.
