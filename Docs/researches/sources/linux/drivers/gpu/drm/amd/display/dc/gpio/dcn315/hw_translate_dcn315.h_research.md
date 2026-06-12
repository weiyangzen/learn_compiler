# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.h

## Purpose
Declares the DCN 3.1.5 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn315_init(struct hw_translate *tr)`.

## Control Flow
No runtime control flow exists.

## Dependencies
No includes; callers need `struct hw_translate`.

## Integration Points
Used by translator dispatch for `DCN_VERSION_3_15`.

## Risks
Version-specific path means issues can hide unless DCN3.15 build coverage is present.

## Test/Build Signals
Compilation of the DCN3.15 translator path validates this file.
