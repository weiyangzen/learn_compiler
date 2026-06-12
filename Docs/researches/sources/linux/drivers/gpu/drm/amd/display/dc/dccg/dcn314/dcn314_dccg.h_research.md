# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn314/dcn314_dccg.h

## Purpose
This header defines DCN 3.14 DCCG register and field maps and exposes the constructor plus DP stream clock override used by the implementation. It extends the DCN 3.1 surface with registers for DSCCLK3, OTG pixel-rate dividers, DTBCLK_P, and the newer DP stream clock fields.

## Important APIs and Data Structures
- `DCCG_REG_LIST_DCN314()` lists DCN 3.14 DCCG registers, mostly mirroring DCN 3.1 but adding `DSCCLK3_DTO_PARAM`, `OTG_PIXEL_RATE_DIV`, and `DTBCLK_P_CNTL`.
- `DCCG_MASK_SH_LIST_DCN314_COMMON(mask_sh)` captures common fields for DTOs, HPO clocks, pixel dividers, DTBCLK_P, audio, dentist, DSC, and gate controls.
- `DCCG_MASK_SH_LIST_DCN314(mask_sh)` adds DPP DTO enable fields, PHY symbol clock fields, DSC DTO enable fields, and dentist divider fields.
- Exposed functions are `dccg314_create()` and `dccg314_set_dpstreamclk()`.

## Control Flow
The header's main behavior is preprocessor expansion. It defines field aliases needed by `REG_UPDATE`, `REG_GET`, and `REG_WAIT` calls in the C file. The common/full split lets related variants reuse a subset of the DCN 3.14 field definitions.

## Dependencies
It includes `dcn31/dcn31_dccg.h` for base declarations and shared DCN 3.1 functions. It depends on generated register names for `OTG_PIXEL_RATE_DIV`, `DTBCLK_P_CNTL`, `DPSTREAMCLK#_SRC_SEL`, and the four-instance DSC and SYMCLK32 fields.

## Integration Points
ASIC resource files include this header to instantiate DCN 3.14 register tables before calling `dccg314_create()`. DCN 3.5 includes this header to extend the same register vocabulary with additional root gate and symbol-clock controls.

## Risks
The mask list repeats `OTG3_PIXEL_RATE_DIVK2`, which is harmless only if duplicate struct-field initialization is accepted in the consuming pattern or hidden by macro generation. The common/full split can hide required fields if a resource mistakenly uses only the common list. Field instance arrays must remain aligned with four OTG/HPO instances.

## Test and Build Signals
Compilation should catch missing generated register fields. Runtime confidence comes from DCN 3.14 display modes that exercise DTBCLK_P source selection, DP stream clock source selection, K1/K2 programming, DSCCLK3 handling, and DIO FIFO resync.
