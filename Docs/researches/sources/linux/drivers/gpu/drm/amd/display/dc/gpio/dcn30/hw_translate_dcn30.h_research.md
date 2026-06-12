# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.h

## Purpose
Declares the DCN 3.0 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn30_init(struct hw_translate *tr)`.

## Control Flow
No runtime control flow is present.

## Dependencies
No includes; consumers must know `struct hw_translate`.

## Integration Points
Used by translation dispatch for multiple DCN 3.x versions.

## Risks
Broad version dispatch means declaration drift can affect many ASIC families.

## Test/Build Signals
DCN 3.x compilation validates the declaration.
