# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.h

## Purpose

This header defines the DCN2 HUBP register and field model and the public DCN20 helper API. It extends the DCN10 base with DCN2 common registers for DMDATA, flip parameters, VMID, cursor0 naming, DCN2 aperture registers, and fields reused by DCN21, DCN30, DCN32, and later headers.

## Important APIs and Data Structures

- `TO_DCN20_HUBP()` casts a generic HUBP pointer to `struct dcn20_hubp`.
- `HUBP_REG_LIST_DCN2_COMMON` adds DCN2 shared registers including `PREFETCH_SETTINGS`, aperture low/high, cursor registers, DMDATA registers, flip parameters, second cursor TTU registers, `DCSURF_FLIP_CONTROL2`, and `VMID_SETTINGS_0`.
- `HUBP_REG_LIST_DCN20` adds DCN20-specific default aperture registers.
- `HUBP_MASK_SH_LIST_DCN2_SHARE_COMMON`, `HUBP_MASK_SH_LIST_DCN2_COMMON`, and `HUBP_MASK_SH_LIST_DCN20` provide field mappings for DCN2 shared and DCN20-specific register sets.
- `DCN2_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN21_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN30_HUBP_REG_COMMON_VARIABLE_LIST`, and later lists define layered register table layouts for descendants.
- `DCN2_HUBP_REG_FIELD_VARIABLE_LIST` and descendant field lists define DMDATA, flip, VMID, DCC, crossbar, row TTU, MALL, VMPG, and 3DLUT fields.
- `struct dcn_hubp2_registers`, `struct dcn_hubp2_shift`, and `struct dcn_hubp2_mask` are broad table structs capable of serving multiple DCN2+ generations.
- `struct dcn20_hubp` embeds `struct hubp`, state, and DCN2 register/shift/mask table pointers.

## Control Flow

The header contributes compile-time macro expansion rather than runtime control flow. ASIC-specific source files expand the register and mask macros into tables, pass those tables to constructors such as `hubp2_construct()`, and then call the declared functions either through `struct hubp_funcs` or directly from later-generation implementations.

## Dependencies

The header includes `../dcn10/dcn10_hubp.h`, making the DCN10 common register/state/API definitions foundational for DCN2. It assumes external definitions for generated register macros and display core structs/enums. The declared functions depend on DML structs, cursor structs, DMDATA attributes, VM aperture attributes, DCC parameters, plane size/address structs, and the generic HUBP interface.

## Integration Points

DCN201, DCN21, and DCN30 files include or rely on this header for shared register structures and helper prototypes. The public function prototypes expose reusable behavior for aperture setup, interdependent timing setup, DMDATA, triple buffering, surface flip control, DCC, surface config, cursor, blanking, readback, and underflow handling.

## Risks

- `struct dcn_hubp2_registers` includes fields for many later generations, so a particular ASIC can have zero or invalid register addresses for optional features.
- Field-list layering means a small macro edit can affect DCN20 and later generations.
- The DCN42 field list is appended to the same shift/mask structs; table initializers must account for extra fields even when not used by DCN20.
- The header mixes truly DCN20-specific pieces with descendant support, so consumers must choose the correct register-list and mask-list macro for the target ASIC.

## Test and Build Signals

Build coverage across DCN20, DCN201, DCN21, DCN30, and later users is the strongest signal for this header. Runtime signals include constructors receiving compatible register tables, optional feature checks guarding absent registers, and no field mismatches in DML validation or register readback. Any generated table change should be validated by compiling all HUBP generations that include this header.
