# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.h

## Purpose
Declares the DCN 4.2 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn42_init(struct hw_translate *tr)`.

## Control Flow
No executable control flow exists.

## Dependencies
No includes are present; callers must declare `struct hw_translate`.

## Integration Points
Used by DCN4.2 translation dispatch and implementation.

## Risks
Only DCN4.2 build paths catch declaration drift.

## Test/Build Signals
Successful DCN4.2 translator compilation validates this header.
