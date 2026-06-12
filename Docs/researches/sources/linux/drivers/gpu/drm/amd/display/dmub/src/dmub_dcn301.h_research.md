# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.h

## Purpose
`dmub_dcn301.h` exposes the DCN301 DMUB register table and inherits the common DCN20 DMUB interface.

## Important APIs/Data Structures
The sole DCN301-specific declaration is `extern const struct dmub_srv_common_regs dmub_srv_dcn301_regs;`. All structure definitions and function declarations come from `dmub_dcn20.h`.

## Control Flow
The header has no runtime control flow. It acts as the symbol declaration layer for code that chooses the DCN301 register mapping.

## Dependencies
It depends on `dmub_dcn20.h`, which supplies the shared register table type and common DMUB hardware function prototypes.

## Integration Points
`dmub_dcn301.c` defines the declared table. ASIC dispatch code can include this header to bind DCN301 hardware to that table while using inherited functions.

## Risks
The header declares no DCN301 behavioral overrides. If DCN301 needs different load, reset, or mailbox handling from the inherited flow, that difference is not represented here.

## Test/Build Signals
Successful compilation validates type visibility. Successful linking validates that the Makefile includes `dmub_dcn301.o` and that the implementation provides `dmub_srv_dcn301_regs`.
