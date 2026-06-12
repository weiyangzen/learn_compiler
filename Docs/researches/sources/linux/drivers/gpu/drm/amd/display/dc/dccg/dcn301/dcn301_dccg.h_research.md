# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.h

## Purpose

`dcn301_dccg.h` defines the DCN301 DCCG register and mask/shift lists and declares the DCN301 constructor.

## Important APIs/Data Structures

- `DCCG_REG_LIST_DCN301()` lists four DPPCLK DTO parameter registers, refclk control, display-clock frequency control, memory power request control, time-base dividers, and gate-disable controls.
- `DCCG_MASK_SH_LIST_DCN301(mask_sh)` lists DTO enable/DB enable fields for DPPCLK0 through DPPCLK3, DTO phase/modulo fields, and refclk fields.
- `dccg301_create()` creates a DCCG object from DC context and common metadata tables.

## Control Flow

The header generates static register metadata through macro expansion. Resource code supplies the generated metadata to `dccg301_create()`, and the common DCCG implementation uses it for register programming.

## Dependencies

It includes `dcn20/dcn20_dccg.h` for shared DCCG structures and macros. It relies on `SR`, `DCCG_SRII`, `DCCG_SFI`, and `DCCG_SF` macro definitions in the resource-build context.

## Integration Points

This header is used by DCN301 resource code and its DCCG implementation to bind hardware register names to the shared DCCG function table.

## Risks

- The list exposes four DPP DTOs; mismatch with pipe count or resource indexing can cause invalid register access.
- Mask and shift lists omit some DCN20 fields, so reused helper functions must only touch fields provided here.
- Register macro names must match generated ASIC register headers.

## Test/Build Signals

Build signals include successful macro expansion for DCN301 register tables. Runtime signals are correct DTO programming, init register writes, and clock-gating/memory-low-power operations on DCN301 systems.
