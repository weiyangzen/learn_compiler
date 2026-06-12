# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.h

## Purpose
Declares the DCE 8 hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dce80_init(struct hw_factory *factory)`.

## Control Flow
No executable logic exists in this file.

## Dependencies
No includes are used; consumers must provide `struct hw_factory`.

## Integration Points
Referenced by the top-level hardware factory selector and implemented by the DCE8 factory source.

## Risks
The prototype is simple, but mismatches would affect all DCE8 version dispatch.

## Test/Build Signals
DCE8-capable build coverage is the useful signal.
