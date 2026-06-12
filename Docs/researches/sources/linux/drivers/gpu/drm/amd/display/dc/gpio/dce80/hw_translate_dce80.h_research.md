# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.h

## Purpose
Declares the DCE 8 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce80_init(struct hw_translate *translate)`.

## Control Flow
No control flow; implementation is in the `.c` file.

## Dependencies
No explicit includes, so callers need a prior `struct hw_translate` declaration.

## Integration Points
Included by DCE8 translation dispatch and implementation code.

## Risks
Prototype mismatch would break DCE8 translator selection at compile time.

## Test/Build Signals
DCE8 build coverage confirms this declaration remains synchronized.
