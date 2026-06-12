# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.h

## Purpose
Declares the DCE 6.0 GPIO translator initializer.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce60_init(struct hw_translate *translate)`.

## Control Flow
There is no runtime logic in the header.

## Dependencies
No includes are present; the including unit must know `struct hw_translate`.

## Integration Points
Used by DCE 6 translation dispatch code and paired implementation.

## Risks
Configuration-gated DCE6 builds may hide prototype issues unless SI support is enabled.

## Test/Build Signals
Successful SI-enabled compilation is the relevant signal.
