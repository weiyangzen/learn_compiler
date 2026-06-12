# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.c

## Purpose
This source implements the DCN3.0.1 timing-generator variant. It mostly reuses DCN30 behavior, but overrides DRR programming to explicitly disable vtotal controls when parameters are absent and uses a DCN301-specific manual trigger setup.

## Important APIs/Data Structures
- `optc301_set_drr()` programs or disables dynamic refresh rate controls.
- `optc301_setup_manual_trigger()` programs TRIGA source, pipe, edge, polarity, frequency, delay, and clear fields.
- `dcn30_tg_funcs` is a local vtable name used for the DCN301 function table, with `set_drr` and `setup_manual_trigger` pointing to DCN301 overrides.
- `dcn301_timing_generator_init()` installs the vtable and standard DCN3 timing limits.

## Control Flow
When valid DRR params contain nonzero min and max totals, the code optionally programs vtotal mid, calls `set_vtotal_min_max()` with off-by-one register values, enables min/max selectors, clears force-lock settings, and sets up manual trigger. When params are null or invalid, it clears vtotal mask/select/force fields and resets min/max totals to zero. Manual trigger setup writes `OTG_TRIGA_CNTL` using source select 21 and the current pipe instance.

## Dependencies
The file includes `reg_helper.h`, `dcn301_optc.h`, `dc.h`, `dcn_calc_math.h`, `dc_dmub_srv.h`, `dml/dcn30/dcn30_fpu.h`, and `dc_trace.h`. It depends on DCN1, DCN2, and DCN30 helper functions declared through included headers.

## Integration Points
DCN301 resource construction calls `dcn301_timing_generator_init()`. The vtable integrates with generic timing-generator users while preserving DCN30 ODM/DSC/lock/pending behavior and applying DCN301-specific DRR semantics.

## Risks
The local vtable is named `dcn30_tg_funcs`, which is easy to confuse with the DCN30 source file's static table but is translation-unit local. DRR disable behavior differs from DCN30/DCN10 and can affect callers that pass null params to mean "leave unchanged." Manual trigger source values are hard-coded and must match hardware.

## Test/Build Signals
Build signals include successful linkage with reused DCN30/DCN20/DCN10 helpers. Runtime signals include DRR enable/disable transitions, manual trigger operation, ODM/DSC behavior inherited from DCN30, and no regressions in pending-state or lock handling.
