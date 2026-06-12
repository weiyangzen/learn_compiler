# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_context_sseu.c

## Purpose
This file implements runtime reconfiguration of a context's SSEU settings on gen8+ platforms by updating the Render Power Clock State (RPCS) field in the context image, including active-context updates through an ordered kernel request.

## Important APIs/Data Structures
- Public API: `intel_context_reconfigure_sseu()`.
- Helpers: `gen8_emit_rpcs_config()` emits a GGTT write into the context image; `gen8_modify_rpcs()` submits an ordered remote update when the target context is active.
- Uses `struct intel_sseu`, `struct intel_context`, and `struct i915_request`.

## Control Flow
`intel_context_reconfigure_sseu()` locks the context pinned state, compares the requested SSEU against the current one, and calls `gen8_modify_rpcs()` if a change is needed. If the context is not active, no remote request is needed and the new value will be applied on later pinning. If active, a kernel request is created on the same engine, serialized against the target context with `intel_context_prepare_remote_request()`, emits `MI_STORE_DWORD_IMM_GEN4` to the RPCS slot in the context image, and submits the request.

## Dependencies
- Includes context, engine PM, GPU command, LRC register, ring, VMA, and SSEU helpers.
- Uses `intel_sseu_make_rpcs()` to encode the hardware register value.
- Requires gen8+ logical render context layout constants such as `LRC_STATE_OFFSET` and `CTX_R_PWR_CLK_STATE`.

## Integration Points
- Called by context parameter/configuration code that changes slice/subslice/EU partitioning.
- Uses the engine kernel context path from `intel_engine_pm.h` for safe remote modification.
- Relies on context pinning and active tracking from `intel_context.c`.

## Risks
- Active context image writes must be ordered through GPU execution; CPU-side writes alone may not stick.
- The function asserts graphics version >= 8 and assumes an LRC-style context image.
- Remote request preparation must keep the target context image and timeline pinned until completion.

## Test/Build Signals
- `GEM_BUG_ON()` validates generation expectations.
- Request submission failures propagate as error returns.
- SSEU-related selftests or userspace context parameter tests provide runtime coverage.
