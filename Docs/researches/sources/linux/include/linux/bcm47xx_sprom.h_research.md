# Research: sources/linux/include/linux/bcm47xx_sprom.h

## Purpose
This header declares BCM47xx SPROM helper interfaces that populate SSB-compatible SPROM data from board sources and register fallback callbacks for systems without direct SPROM access.

## Important APIs/Data Structures
The header forward-declares `struct ssb_sprom`. Under `CONFIG_BCM47XX_SPROM`, it exposes `bcm47xx_fill_sprom()` and `bcm47xx_sprom_register_fallbacks()`. Disabled builds provide a no-op fill helper and an `-ENOTSUPP` fallback registration result.

## Control Flow
BCM47xx platform or bus code registers fallback providers, then consumers ask to fill an SPROM structure using a prefix and fallback policy. The implementation is expected to merge NVRAM-derived or board-specific values into the shared SSB SPROM format.

## Dependencies
It depends on errno, types, vmalloc availability, and the external SSB SPROM structure.

## Integration Points
SSB/BCMA wireless drivers, BCM47xx board setup, NVRAM parsing, and fallback SPROM registration paths use this interface.

## Risks
Risks include silent no-op behavior in disabled builds, wrong NVRAM prefix selection, incomplete fallback data, and compatibility assumptions between BCM47xx and SSB SPROM layouts.

## Test/Build Signals
Build signals include enabled/stub configuration coverage. Runtime signals include populated MAC/board fields, fallback registration success, and expected `-ENOTSUPP` when the feature is not configured.
