# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.h

## Purpose
This header defines DCN3.0 OPTC register lists, mask/shift fields, and function declarations for the DCN3 timing-generator implementation.

## Important APIs/Data Structures
- `OPTC_COMMON_REG_LIST_DCN3_BASE()` defines the DCN3 base OTG/ODM/VTG/GSL/CRC/DRR register set.
- `OPTC_COMMON_REG_LIST_DCN3_0()` extends the base with GSL windows, vupdate keepout, DSC start, CRC control, DRR trigger/change, ODM data format/bytes/width/memory config, DWB source, and pipe update status.
- `OPTC_COMMON_MASK_SH_LIST_DCN3_BASE()` describes DCN3 timing, lock, blank color, clock, interrupt, underflow, GSL, CRC, trigger, and DRR fields.
- `OPTC_COMMON_MASK_SH_LIST_DCN3_0()` and `OPTC_COMMON_MASK_SH_LIST_DCN30()` add generation-specific fields for global update lock, GSL windows, vupdate keepout, DSC, CRC data format, ODM segmentation, memory config, DRR trigger/change, and update-pending state.
- Declared functions include DCN30 initialization, lock helpers, output mux, blank color, DRR trigger/change, DSC, timing DB mode, ODM, pending queries, and TG init.

## Control Flow
The header supplies generated metadata for DCN3 implementations and declares the function surface installed into timing-generator vtables. DCN301 includes this header to reuse DCN30 APIs while overriding a few behaviors.

## Dependencies
It includes `dcn20/dcn20_optc.h`, inheriting DCN2 declarations and base OPTC structures. It depends on `enum otg_out_mux_dest`, `enum optc_dsc_mode`, `struct timing_generator`, `struct dc_crtc_timing`, and generated register macros.

## Integration Points
DCN30 and DCN301 resource construction include this header for register-table macros and function declarations. Higher display code reaches these functions through `timing_generator_funcs`.

## Risks
The register and field lists duplicate some entries already present in base macros, so table generation must match expected ordering. Empty extension macros such as `V_TOTAL_REGS_DCN30_SRI` and `DCN30_VTOTAL_REGS_SF` are hooks for variants and can hide missing variant support if misused. The header declares `optc3_set_timing_db_mode()`, while the inspected implementation uses a static `optc3_set_timing_double_buffer()` helper, so declarations and definitions should be checked in full build context.

## Test/Build Signals
Compilation across DCN30/DCN301 validates symbol and macro consistency. Runtime signals include ODM combine, DSC, DRR, update pending, global lock, output mux, and blank color behavior.
