# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h

## Purpose

`dcn303_dccg.h` defines the DCCG register and mask/shift list for DCN3.03 hardware, a smaller DCCG variant with two DPP DTO instances and two OTG pixel-rate controls.

## Important APIs/Data Structures

- `DCCG_REG_LIST_DCN3_03()` lists `DPPCLK_DTO_CTRL`, DTO parameters for DPPCLK0 and DPPCLK1, refclk control, display-clock frequency control, and OTG pixel-rate controls for OTG0 and OTG1.
- `DCCG_MASK_SH_LIST_DCN3_03(mask_sh)` lists DTO enable/DB enable fields for two DPPCLK instances, DTO phase/modulo fields, refclk fields, display-clock frequency-change fields, FIFO error-detection fields, and OTG add/drop pixel fields for two OTGs.

## Control Flow

The header contributes compile-time metadata only. Resource files expand these macros into register, shift, and mask tables that shared DCCG helper functions use for runtime programming.

## Dependencies

It includes `dcn30/dcn30_dccg.h` for shared DCN3/DCN20 DCCG structures and macro conventions. It relies on `SR`, `DCCG_SRII`, `DCCG_SFI`, `DCCG_SF`, and `DCCG_SFII`.

## Integration Points

DCN3.03 resource code uses these macros to describe its reduced DCCG register surface while still using common DCCG operation implementations.

## Risks

- Only two DPP/OTG instances are listed; callers must not use higher instance indexes on this generation.
- The mask list must include every field touched by reused helpers, especially FIFO override and OTG add/drop.
- Register naming must match ASIC-generated headers exactly.

## Test/Build Signals

Build signals include resource table macro expansion for DCN3.03. Runtime signals include correct DTO programming for two pipes, display-clock change status handling, FIFO override, and OTG add/drop pixel control on DCN3.03 hardware.
