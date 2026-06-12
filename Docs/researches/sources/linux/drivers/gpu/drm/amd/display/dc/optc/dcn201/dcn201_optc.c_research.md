# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.c

## Purpose
This source implements the DCN2.0.1 timing-generator variant. It combines DCN1 and DCN2 behavior with local triple-buffer lock/unlock, a timing validator that permits interlace unlike DCN10 validation, one-segment OPTC source readback, and a DCN201 vtable.

## Important APIs/Data Structures
- Static helpers are `optc201_triplebuffer_lock()`, `optc201_triplebuffer_unlock()`, `optc201_validate_timing()`, and `optc201_get_optc_source()`.
- `dcn201_tg_funcs` is the generation-specific `struct timing_generator_funcs` table.
- `dcn201_timing_generator_init()` installs the vtable and timing limits, with `min_h_sync_width` set to 8.
- The implementation uses `struct optc`, `struct timing_generator`, and `struct dc_crtc_timing`.

## Control Flow
Triple-buffer lock selects the current OTG as update-lock owner, enables vupdate keepout, asserts master update lock, and waits for lock status; unlock clears the lock and keepout. Timing validation checks supported 3D formats, maximum totals, minimum blanking, and sync widths but does not reject interlace. Source readback reads only segment 0 and reports one source OPP. Initialization sets hardware limits and installs a vtable that reuses DCN1/DCN2 helpers for most operations.

## Dependencies
The file includes `reg_helper.h`, `dcn201_optc.h`, `dcn10/dcn10_optc.h`, and `dc.h`. It depends on DCN1/2 helper implementations and generated fields for update lock, vupdate keepout, and ODM segment source selection.

## Integration Points
DCN201 resource code calls `dcn201_timing_generator_init()`. The resulting timing generator supports DCN2 CRTC enable, DSC configuration, CRC, manual trigger, and base DCN1 timing programming while using DCN201-specific validation and source behavior.

## Risks
The vtable disables DWB source selection and reports a single source regardless of segment-one state, which must match DCN201 hardware capability. The min horizontal sync width differs from DCN10/DCN20. Triple-buffer lock waits can timeout if update-lock status does not assert.

## Test/Build Signals
Build signals include successful linking with DCN1/DCN2 helper symbols. Runtime signals include modeset validation for interlace-capable timings, update-lock behavior, DSC/CRC operation, and correct source readback for single-segment use.
