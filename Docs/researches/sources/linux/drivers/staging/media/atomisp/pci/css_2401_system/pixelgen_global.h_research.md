# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/pixelgen_global.h

## Purpose
Defines global PixelGen sync generator, test pattern, and PRBS configuration types for ISP2401.

## Important APIs/Data Structures
Defines `isp2401_sync_generator_cfg_t`, PixelGen mode enum values, `pixelgen_tpg_cfg_t`, and `pixelgen_prbs_cfg_t` with dimensions, timing, pattern, seed, and data-type fields.

## Control Flow
No executable flow. Structures are passed to PixelGen configuration code.

## Dependencies
Depends on `type_support.h`.

## Integration Points
Used by PixelGen public/private helpers for synthetic input generation through the input system.

## Risks
Timing and format fields must align with downstream receiver expectations. Invalid synthetic stream dimensions can expose pipeline assumptions differently than real sensors.

## Test/Build Signals
Build validates config type use. Runtime signal is correct TPG/PRBS stream generation and PixelGen state readback.
