# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.h

## Purpose
This header defines the public policy and synthetic-SoC-state construction interface for DML2.0.

## Important APIs and data structures
- `struct dml2_policy_build_synthetic_soc_states_params` carries the input bounding box, input state table, DCFCLK STA array, STA count, and output state table.
- `struct dml2_policy_build_synthetic_soc_states_scratch` provides one temporary `soc_state_bounding_box_st` entry.
- `dml2_policy_build_synthetic_soc_states()` builds a normalized `soc_states_st`.
- `build_unoptimized_policy_settings()` initializes `dml_mode_eval_policy_st` defaults for a DML project.

## Control flow
There is no executable control flow in this header. It establishes a small interface consumed by native DML2 initialization and wrapper mode-support code.

## Dependencies
The header includes `display_mode_core_structs.h` for all DML state, bounding-box, project, and policy types. It depends on the implementation in `dml2_policy.c`.

## Integration points
`dml2_translation_helper.c` fills the parameter struct and invokes state synthesis. `dml2_wrapper_fpu.c` invokes policy initialization before validation and temporary G6 read watermark calculations.

## Risks
The parameter struct uses raw pointers with no size metadata beyond `num_dcfclk_stas`; callers must ensure arrays are valid and output storage can hold all generated states.

## Test/build signals
Compile success confirms type visibility for DML2 native construction. Runtime validation is visible through successful SoC state initialization and stable mode-support results across clock-table overrides.
