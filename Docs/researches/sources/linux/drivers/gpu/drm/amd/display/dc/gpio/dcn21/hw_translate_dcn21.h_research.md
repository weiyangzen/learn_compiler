# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.h

## Purpose
Declares the DCN 2.1 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn21_init(struct hw_translate *tr)`.

## Control Flow
No runtime flow exists.

## Dependencies
No includes are used; callers must provide `struct hw_translate`.

## Integration Points
Used by DCN 2.1 translator dispatch and implementation.

## Risks
Prototype mismatch would block DCN2.1 builds.

## Test/Build Signals
Build success of translation dispatch validates the header.
