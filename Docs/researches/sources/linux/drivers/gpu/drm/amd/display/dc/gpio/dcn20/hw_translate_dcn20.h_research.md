# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.h

## Purpose
Declares the DCN 2.0 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn20_init(struct hw_translate *tr)`.

## Control Flow
No executable flow is present.

## Dependencies
Relies on consumers to have `struct hw_translate` declared.

## Integration Points
Used by DCN2 translation dispatch and implementation code.

## Risks
Prototype or include-order issues surface only at compile time.

## Test/Build Signals
Successful DCN2 translator build validates the declaration.
