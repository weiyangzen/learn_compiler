# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.h

## Purpose
This header defines the DCN 3.1 OPTC register and field lists plus the public DCN31 OPTC helper prototypes used by ASIC-specific resource tables.

## Important APIs/Data Structures
- `OPTC_COMMON_REG_LIST_DCN3_1(inst)` enumerates OTG, ODM, VTG, CRC, GSL, DSC, DRR, DWB, and interrupt registers for a timing-generator instance.
- `OPTC_COMMON_MASK_SH_LIST_DCN3_1(mask_sh)` enumerates field masks and shifts used by register helper macros.
- Public prototypes include `dcn31_timing_generator_init()`, `optc31_immediate_disable_crtc()`, `optc31_set_drr()`, `optc3_init_odm()`, `optc31_read_otg_state()`, and `optc31_read_reg_state()`.

## Control Flow
This header has no executable control flow. ASIC register tables include the register-list macro to populate `struct dcn_optc_registers`, and matching shift/mask tables include the mask-list macro. Source files then use the exported helpers through function tables or direct calls from derived DCN versions.

## Dependencies
It includes `dcn10/dcn10_optc.h` for base OPTC types, field-list conventions, and timing-generator data structures. The macros depend on register-name macros such as `SRI`, `SR`, and `SF` being defined by the including resource file.

## Integration Points
The register and mask macros are the bridge between generated hardware register headers and the generic OPTC register helper code. Derived DCN versions reuse the exported helpers for DRR, ODM init, immediate disable, and diagnostic readback.

## Risks
The register list and mask list must stay aligned with the fields used in `dcn31_optc.c`; missing entries cause build failures or invalid register access. Duplicate entries for some global control registers are harmless only if table initializers tolerate repeated designators. Derived ASICs that reuse this header must verify that all listed registers exist.

## Test/Build Signals
Compile coverage of DCN31 resource tables is the primary signal. Runtime signals include successful register reads/writes for CRC, DRR, ODM, interrupt destination, and state-readback paths on DCN31-family hardware.
