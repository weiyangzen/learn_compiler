# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/pixelgen_private.h

## Purpose
Implements private PixelGen register access and state dump helpers for ISP2401 generated input.

## Important APIs/Data Structures
Provides PixelGen register load/store helpers, sync-generator configuration access, TPG/PRBS state reads, soft reset handling, and dump routines using `pixelgen_ctrl_state_t`.

## Control Flow
Helpers assert valid PixelGen ids, compute register addresses from base arrays and offsets, then read/write through `ia_css_device_*`. State routines collect control registers and dump them for diagnostics.

## Dependencies
Depends on `pixelgen_public.h`, `PixelGen_SysBlock_defs.h`, `device_access.h`, and `assert_support.h`.

## Integration Points
Used by PixelGen public/configuration paths that drive synthetic image sources into ISYS.

## Risks
Private helpers are tightly bound to generated register definitions. Header-defined functions need controlled inclusion to avoid duplicate symbols.

## Test/Build Signals
Build validates PixelGen ids, register offsets, and base arrays. Runtime validation is working test-pattern/PRBS generation and correct state readback.
