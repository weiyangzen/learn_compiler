# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.h

## Purpose
Declares the DCN 3.2-family GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn32_init(struct hw_translate *tr)`.

## Control Flow
No executable behavior is present.

## Dependencies
No includes; callers must know `struct hw_translate`.

## Integration Points
Used by translator dispatch for DCN 3.2 and later 3.x versions.

## Risks
A declaration mismatch affects several hardware version paths.

## Test/Build Signals
Successful DCN3.2+ builds validate this header.
