# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.h

## Purpose
This header defines DCN401 OPTC mask/shift fields and declares the public DCN401 timing-generator helpers used by DCN401 and later DCN42 code.

## Important APIs/Data Structures
- `OPTC_COMMON_MASK_SH_LIST_DCN401(mask_sh)` lists fields for OTG timing, update locks, CRC, GSL, ODM source/memory/last-width, DRR, P-state keepout, pipe-update status, and interrupt destination.
- Public helpers include `dcn401_timing_generator_init()`, `optc401_set_drr()`, `optc401_set_vtotal_min_max()`, `optc401_program_global_sync()`, enable/disable/phantom controls, ODM combine/bypass, output mux, update-lock wait, and VUPDATE keepout.

## Control Flow
The header does not execute code. Resource tables expand the mask-list macro and source files install the declared functions into timing-generator vtables. DCN42 also reuses many DCN401 functions directly.

## Dependencies
It includes `dcn10/dcn10_optc.h` for base structures and requires `SF` plus generated register constants from the including resource file. Several prototypes depend on common DC types such as `struct timing_generator`, `struct dc_crtc_timing`, and `enum otg_out_mux_dest`.

## Integration Points
This is the register-field contract for DCN401 OPTC code and a compatibility layer for DCN42 reuse. It connects ODM, DRR/FAMS, P-state keepout, update locks, and output mux controls to the common timing-generator interface.

## Risks
Field-list drift is high impact because DCN401 functions access many fields also reused by DCN42. The header exposes helpers with direct hardware side effects, so callers must use them only with compatible register tables. `OPTC_SEGMENT_WIDTH_LAST` and P-state fields are required for newer ODM/global-sync paths.

## Test/Build Signals
Compilation of DCN401 and DCN42 resource code validates macro coverage. Runtime signals include output mux switching, update lock wait success/failure behavior, VUPDATE keepout programming, FAMS/FAMS2 DRR operations, and ODM combine programming with last-segment width.
