# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.h

## Purpose
This header defines the DCN 4.2 DCCG field map and declares the DCN 4.2-specific APIs. It extends the DCN 4.01 register vocabulary with a separate OTG add/drop register, DISPCLK FIFO resync control, and optional fifth-PHY/fifth-SYMCLK fields.

## Important APIs and Data Structures
- `DCCG_MASK_SH_LIST_DCN42_COMMON(mask_sh)` defines common DCN 4.2 fields for DPP, DISPCLK frequency change, DPP DTO, PHY clocks A-D, DP/HDMI stream clocks, SYMCLK32 controls including LE0-LE3, pipe DTO source, `OTG_ADD_DROP_PIXEL_CNTL`, TMDS and DP DTO integer fields, DTBCLK_P, audio DTO source, dentist controls, gate-disable controls, DSC, SYMCLK FE/BE, and DP stream gates.
- `DCCG_MASK_SH_LIST_DCN42(mask_sh)` extends the common list with PHYE, DSCCLK3, SYMCLKE, PHYE refclk, SYMCLKE gates, and `RESYNC_FIFO_LEVEL_ADJUST_EN`.
- Public prototypes cover OTG add/drop, global FGC, PHY symbol clock control, pixel divider programming, FIFO resync, and object creation.

## Control Flow
The header contributes compile-time register map definitions only. Its field coverage determines whether `dccg42_funcs` can call inherited DCN 3.5 and DCN 4.01 helpers safely.

## Dependencies
It includes `dcn401/dcn401_dccg.h`, inheriting DCN 4.01 public APIs and earlier DCCG types. It requires generated DCN 4.2 register definitions for new add/drop and resync fields and for optional PHYE/SYMCLKE paths.

## Integration Points
DCN 4.2 resource code uses these macros to populate register shift/mask tables before calling `dccg42_create()`. Inherited helpers from DCN 3.5 and 4.01 rely on fields declared here, so this header is the compatibility layer between reused code and DCN 4.2 hardware names.

## Risks
The mask list contains duplicate PHYESYMCLK root-gate entries and duplicated pipe DTO source fields from the common list, which may indicate copy-paste drift. The common/full split means hardware variants without PHYE/SYMCLKE must choose the correct macro. The field list must stay aligned with helpers inherited from earlier generations, not just functions defined in `dcn42_dccg.c`.

## Test and Build Signals
Compilation of DCN 4.2 resources validates field availability. Runtime signals should cover OTG add/drop register writes, FIFO resync pulse/wait behavior, PHYE/SYMCLKE paths where present, DP DTO operation, DSC clock control, and global fine-grain clock-gating toggles.
