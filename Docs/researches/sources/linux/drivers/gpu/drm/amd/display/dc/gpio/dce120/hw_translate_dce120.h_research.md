# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.h

## Purpose
Declares the initializer for the DCE 12 GPIO translator.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce120_init(struct hw_translate *tr)` and otherwise only carries an include guard.

## Control Flow
No runtime flow exists in this header.

## Dependencies
The header does not include dependencies, so the including translation selector must provide `struct hw_translate`.

## Integration Points
Used by DCE 12 translator implementation and version dispatch code.

## Risks
Prototype drift between this header and implementation would break the factory/translator initialization build.

## Test/Build Signals
Successful compilation of the selector and implementation is the main signal.
