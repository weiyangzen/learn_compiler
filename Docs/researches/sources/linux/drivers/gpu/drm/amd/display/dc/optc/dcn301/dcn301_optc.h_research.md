# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.h

## Purpose
This header declares the DCN3.0.1 timing-generator initializer and the two DCN301-specific function overrides for manual trigger and DRR programming.

## Important APIs/Data Structures
- `dcn301_timing_generator_init(struct optc *optc1)` installs the DCN301 timing-generator vtable.
- `optc301_setup_manual_trigger(struct timing_generator *optc)` declares the DCN301 TRIGA setup routine.
- `optc301_set_drr(struct timing_generator *optc, const struct drr_params *params)` declares the DCN301 DRR programming routine.

## Control Flow
The header provides declarations only. Runtime flow is in `dcn301_optc.c`, where the init function installs a mostly DCN30-compatible vtable with these two overrides.

## Dependencies
It includes `dcn20/dcn20_optc.h` and `dcn30/dcn30_optc.h`, inheriting the base `struct optc`, `struct timing_generator`, `struct drr_params`, and DCN30 helper declarations.

## Integration Points
DCN301 resource code includes this header to initialize timing generators. The declared overrides are used as vtable callbacks for dynamic refresh rate and manual trigger setup.

## Risks
Because most behavior is inherited from DCN30 through included declarations, any mismatch between DCN301 hardware and reused DCN30 assumptions must be handled in the implementation. This header does not define register macro variants, so DCN301 register-table compatibility is expected to come from DCN20/DCN30 definitions.

## Test/Build Signals
Compilation validates declarations and reused includes. Runtime signals include correct DCN301 modesets, DRR enable/disable behavior, and manual trigger behavior under variable refresh flows.
