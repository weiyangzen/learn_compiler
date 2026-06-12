# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/PixelGen_SysBlock_defs.h

## Purpose
Defines PixelGen system-block register offsets and bitfield constants.

## Important APIs/Data Structures
Contains register indices and field positions/widths for sync generator, TPG, PRBS, and soft reset controls.

## Control Flow
No runtime flow. Constants are consumed by PixelGen private/public register code.

## Dependencies
Self-contained generated-style hardware definition header.

## Integration Points
Used by `pixelgen_private.h` to calculate register accesses and decode state.

## Risks
These constants are hardware ABI. Any mismatch causes incorrect PixelGen programming while still compiling.

## Test/Build Signals
Build validates referenced macro names. Runtime signal is PixelGen configuration readback matching requested synthetic input settings.
