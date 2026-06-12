# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.h

## Purpose
This header defines the DCN 3.2 DCCG field map and constructor prototype. It captures the register fields required by the DCN 3.2 implementation while reusing the DCN 3.1 public surface.

## Important APIs and Data Structures
- `DCCG_SFII()` defines indexed field initializers for generated per-instance register fields.
- `DCCG_MASK_SH_LIST_DCN32(mask_sh)` enumerates fields for DPP DTOs, HDMI char/stream clocks, PHY symbol clocks, DP stream clocks with source selection, SYMCLK32 SE/LE controls, OTG pixel-rate controls, pixel dividers, DTBCLK_P controls, audio DTO source, and dentist divider/status fields.
- `dccg32_create()` is the only declared function.

## Control Flow
This header contributes compile-time table expansion only. The C implementation consumes these field entries through the `REG_*` helper macros to perform hardware programming.

## Dependencies
It includes `dcn31/dcn31_dccg.h` for shared types, enums, and DCN 3.1 function declarations. It also depends on generated register-field definitions for all listed fields, especially `DPSTREAMCLK#_SRC_SEL`, `OTG_PIXEL_RATE_DIVK#`, and `DENTIST_DISPCLK_*`.

## Integration Points
DCN 3.2 resource code uses this macro to initialize `dccg_shift` and `dccg_mask` instances passed into `dccg32_create()`. The header aligns DCN 3.2 with the generic DCCG object model and with DCN 3.1 helpers reused by the function table.

## Risks
The macro repeats `OTG3_PIXEL_RATE_DIVK2`, indicating potential copy-paste drift. The header does not define a DCN 3.2 register-list macro in this file, so consumers must combine this field list with an appropriate register list from another header or resource definition. Missing fields will surface as build failures or incorrect register programming.

## Test and Build Signals
Successful DCN 3.2 driver builds are the primary signal. Runtime signals include correct DP stream source selection, K1/K2 divider programming, and dentist read/write divider access.
