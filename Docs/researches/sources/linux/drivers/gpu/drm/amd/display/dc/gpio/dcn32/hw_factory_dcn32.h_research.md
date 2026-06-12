# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.h

## Purpose
Declares the DCN 3.2-family GPIO hardware factory initializer.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn32_init(struct hw_factory *factory)`.

## Control Flow
No executable logic exists.

## Dependencies
No includes; `struct hw_factory` must be available to the including unit.

## Integration Points
Used by the top-level factory selector for several DCN 3.x versions.

## Risks
Because multiple versions dispatch here, a prototype issue has broad build impact.

## Test/Build Signals
Compilation of DCN 3.2+ display paths is the relevant signal.
