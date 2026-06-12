# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.h

## Purpose
This header defines the DCN 4.01 DCCG field map and public APIs. It adapts the DCCG interface to a register model with DP DTO integer fields, TMDS pixel-rate dividers, four SYMCLK32 LE instances, root gate controls, and SYMCLK FE/BE routing fields.

## Important APIs and Data Structures
- `DCCG_MASK_SH_LIST_DCN401(mask_sh)` declares fields for DPP clock enables/DTO params, PHY symbol enables and sources, DP/HDMI stream clocks, SYMCLK32 SE/LE controls, pipe DTO source selection, OTG add/drop, TMDS pixel-rate and DP DTO integer fields, DTBCLK_P controls, gate-disable controls, DP DTO enables, DSC clock controls, and SYMCLK FE/BE fields.
- Declared functions include creation, init, DPP DTO update, ref-frequency lookup, DP stream clock selection, SYMCLK32 LE control, DP stream disable, DSC DTO/refclk control, pixel divider get/set, DP DTO programming, SYMCLK SE control, DTBCLK_P source control, and PHY symbol clock control.

## Control Flow
The header itself only expands register and field tables. The function declarations expose the DCN 4.01 implementation to resource and variant code.

## Dependencies
It includes `dcn32/dcn32_dccg.h`, inheriting earlier DCCG declarations and macro conventions. It depends on generated DCN 4.01 register definitions for DP DTO, SYMCLK32 LE2/LE3, root-gate, and SYMCLK fields.

## Integration Points
DCN 4.01 resource code uses this field list to build the `dccg_shift` and `dccg_mask` tables passed to `dccg401_create()`. DCN 4.2 includes this header and reuses many of the declared DCN 4.01 functions.

## Risks
`dccg401_set_src_sel()` is declared but not defined in the listed C file, so any new caller would fail link unless another translation unit supplies it. The mask list repeats some pipe DTO source entries and relies on consumers tolerating duplicate macro fields. Since this header includes older DCN 3.2 definitions, overlapping field names must map correctly to the DCN 4.01 generated register set.

## Test and Build Signals
Successful DCN 4.01 builds validate most field availability. Runtime coverage should include DP DTO programming, TMDS divider changes, SYMCLK32 LE2/LE3 enable/disable, DP stream clock gating, and optional SYMCLKE paths where masks are present.
