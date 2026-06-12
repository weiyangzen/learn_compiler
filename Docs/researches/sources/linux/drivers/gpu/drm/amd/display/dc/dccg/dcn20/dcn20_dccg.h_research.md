# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.h

## Purpose

`dcn20_dccg.h` defines the shared DCCG register, mask, shift, and object layout for DCN2-family display clock generators. It also declares the base DCN2 DCCG operations and constructor/destructor used by generation-specific implementations.

## Important APIs/Data Structures

- Register-list macros include `DCCG_COMMON_REG_LIST_DCN_BASE()` and `DCCG_REG_LIST_DCN2()`.
- Mask/shift macros include `DCCG_COMMON_MASK_SH_LIST_DCN_COMMON_BASE()`, `DCCG_MASK_SH_LIST_DCN2()`, and `DCCG_MASK_SH_LIST_DCN2_1()`.
- Field-list macros define the members used by `struct dccg_shift` and `struct dccg_mask` across DCN2, DCN3, DCN31, DCN314, DCN32, DCN35, DCN401, and DCN42 variants.
- `struct dccg_registers`, `struct dccg_shift`, `struct dccg_mask`, and `struct dcn_dccg` store register addresses and bit metadata.
- Declared operations include DTO update, ref-frequency query, FIFO override, OTG add/drop pixel, init, refclk setup, clock gating, memory low power, S0i3 marker check, create, and destroy.

## Control Flow

The header contributes compile-time code generation. ASIC-specific resource files expand register and mask-list macros into static tables, pass those tables to constructors, and the C implementation uses `REG`, `FN`, and register helper macros to program hardware through the stored metadata.

## Dependencies

It includes `dccg.h`, which defines the base DCCG object and function table. It relies on register macro conventions such as `SR`, `DCCG_SRII`, `DCCG_SF`, `DCCG_SFI`, and `DCCG_SFII` supplied by generation resource headers or register-helper infrastructure.

## Integration Points

This is the base header for several DCCG generations. DCN201, DCN21, DCN30, DCN301, DCN302, and DCN303 headers or implementations include it directly or indirectly to share common register layout and function declarations.

## Risks

- Macro-generated field lists must stay aligned with all generation-specific register tables.
- Adding fields to one field-list variant may require struct layout and initialization changes across many ASICs.
- Optional registers are represented as table entries; implementation must check presence where hardware may omit them.

## Test/Build Signals

Build signals are strong: any mismatch between macro-expanded registers, masks, shifts, and implementation field names usually fails compilation. Runtime signals include correct DCCG programming across DCN2-family ASICs using tables generated from these macros.
