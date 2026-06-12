# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rc6_types.h

## Purpose
`intel_rc6_types.h` defines RC6 residency identifiers and the GT-owned RC6 state structure.

## Important APIs/Data Structures
- `enum intel_rc6_res_type` names residency counters for locked RC6, RC6, RC6p, RC6pp, and VLV media aliasing.
- `struct intel_rc6` stores residency registers, previous hardware samples, accumulated software residency, control enable bits, BIOS state, optional power-context object, and state flags (`supported`, `enabled`, `manual`, `wakeref`, `bios_state_captured`).

## Control Flow
The structure is filled by `intel_rc6_init()`, programmed by enable/park/unpark/disable paths, updated by residency reads, and cleaned by `intel_rc6_fini()`. The `prev_hw_residency` plus `cur_residency` arrays implement software extension of wrapping hardware counters.

## Dependencies
The header depends on Linux spinlock/types and `intel_engine_types.h` for `i915_reg_t`. It forward-declares GEM object storage for VLV/CHV power contexts.

## Integration Points
`struct intel_gt` embeds `struct intel_rc6`. Debug and PM code use the enum IDs when querying residency. GEM/stolen memory integration appears through `pctx`.

## Risks
The arrays must stay indexed consistently with `INTEL_RC6_RES_MAX`. Flags are compact bitfields and must be updated under the lifecycle assumptions in `intel_rc6.c`. Residency accumulation can be wrong if state is not sanitized across suspend/resume or reset.

## Test/Build Signals
Build coverage comes from `intel_rc6.c` and GT type users. Runtime signals include correct support/enabled flag transitions and monotonic residency values.
