# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.h

## Purpose
This header defines the DCN2.0.1 OPTC register and field list variant and declares the DCN201 timing-generator initializer.

## Important APIs/Data Structures
- `TG_COMMON_REG_LIST_DCN201()` extends the base DCN register list with global controls, GSL windows, vupdate keepout, DSC start, ODM data format/bytes/width, and DWB source select.
- `TG_COMMON_MASK_SH_LIST_DCN201()` adds fields for master-update DB coordinates, global update lock, GSL windows, vupdate keepout, DSC start, ODM source/DSC fields, and DWB source fields.
- `dcn201_timing_generator_init()` installs the DCN201 vtable and timing limits.

## Control Flow
This header supplies the register metadata needed for the implementation to reuse DCN1/DCN2 timing-generator code with DCN201-specific register availability.

## Dependencies
It includes `dcn20/dcn20_optc.h`, inheriting DCN2 function declarations and base OPTC metadata. It depends on generated register helper macros and DCN201-compatible register fields.

## Integration Points
DCN201 resource construction includes this header to build register tables and initialize timing generators. The implementation uses these field lists for update-lock, DSC, GSL, ODM source, and DWB-related register access.

## Risks
The mask list includes `OPTC_DWB1_SOURCE_SELECT` twice, which may be intentional compatibility or a copy-paste issue; generated struct initialization must tolerate it. DCN201 omits some DCN20 registers such as CRC control 2 and memory config from this local register list, so using DCN20-only helpers must match actual table availability.

## Test/Build Signals
Compilation validates field availability. Runtime signals include successful DCN201 modesets, DSC source programming, GSL/update-lock behavior, and no invalid register access in paths shared with DCN20.
