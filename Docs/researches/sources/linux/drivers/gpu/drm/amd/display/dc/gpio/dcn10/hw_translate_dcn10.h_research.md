# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.h

## Purpose
Declares the DCN 1.0 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn10_init(struct hw_translate *tr)`.

## Control Flow
No executable logic is present.

## Dependencies
Requires consumers to have the `struct hw_translate` declaration in scope.

## Integration Points
Used by DCN 1.x translation dispatch and implementation.

## Risks
Prototype drift would break DCN 1.x translator setup.

## Test/Build Signals
Compilation of the translation selector is the relevant signal.
