# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_local.h

## Purpose
Defines local PixelGen controller state for diagnostics.

## Important APIs/Data Structures
Defines `pixelgen_ctrl_state_t` with sync-generator, test-pattern-generator, PRBS, and soft-reset state fields.

## Control Flow
No executable flow. Private PixelGen helpers fill and dump this structure.

## Dependencies
Depends on `pixelgen_global.h`.

## Integration Points
Used by PixelGen private accessors when inspecting generated-input configuration.

## Risks
State fields must remain aligned with `PixelGen_SysBlock_defs.h` register offsets. Missing fields reduce diagnostic value.

## Test/Build Signals
Build validates `hrt_data`. Runtime signal is meaningful PixelGen state dumps when using test pattern or PRBS input.
