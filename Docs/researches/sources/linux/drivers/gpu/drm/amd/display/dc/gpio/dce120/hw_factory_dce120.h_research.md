# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.h

## Purpose
Declares the DCE 12.0 hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dce120_init(struct hw_factory *factory)`. The only local symbol is the include guard.

## Control Flow
This header has no executable control flow; factory setup happens in the `.c` file.

## Dependencies
No headers are included, so callers must already know `struct hw_factory`.

## Integration Points
Consumed by the top-level factory selector and paired with `hw_factory_dce120.c`.

## Risks
The minimal declaration pattern is fragile if included without the generic factory declaration, but it avoids extra include coupling.

## Test/Build Signals
The relevant build signal is successful prototype matching between selector and implementation.
