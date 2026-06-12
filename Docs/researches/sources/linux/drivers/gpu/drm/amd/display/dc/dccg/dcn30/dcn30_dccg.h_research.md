# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.h

## Purpose

`dcn30_dccg.h` extends the DCN20 DCCG register and mask lists for DCN30 hardware and declares DCN3/DCN30 constructors.

## Important APIs/Data Structures

- `DCCG_REG_LIST_DCN30()` includes the DCN2 register list and adds HDMI character clock controls, OTG pixel-rate controls for OTG2 through OTG5, and PHY A/B/C symclk controls.
- `DCCG_MASK_SH_LIST_DCN3(mask_sh)` includes DCN2 masks and adds HDMICHARCLK enable/source and PHY symclk force enable/source fields.
- `dccg3_create()` and `dccg30_create()` instantiate DCCG objects using caller-provided register, shift, and mask tables.

## Control Flow

The header controls compile-time table expansion. Resource files expand the register and mask macros into static metadata consumed by the constructors and register helper macros.

## Dependencies

It includes `dcn20/dcn20_dccg.h` for common register lists, structures, and helper declarations. It relies on register-table macros such as `DCCG_SRII`, `SR`, and `DCCG_SF`.

## Integration Points

This header connects DCN30 ASIC resource definitions to shared DCCG implementation code. Later DCN3 variants also include it to reuse or extend the DCN3 register list style.

## Risks

- Added registers must match the actual DCN30 register map and array indexing.
- Mask-list additions must correspond to fields present in `struct dccg_shift` and `struct dccg_mask`.
- Missing fields for OTG or PHY instances can break clock programming for multi-display configurations.

## Test/Build Signals

Build signals include successful macro expansion in DCN30 resource files. Runtime signals include HDMI character clock control, PHY symclk selection, and OTG pixel rate add/drop controls working across all exposed instances.
