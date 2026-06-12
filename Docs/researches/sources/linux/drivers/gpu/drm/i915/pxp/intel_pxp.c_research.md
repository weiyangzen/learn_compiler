# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp.c

## Purpose
Coordinates Protected Xe Path support: capability checks, allocation, backend selection, hardware enable/disable, arb session start/end, key validation, and protected context invalidation.

## Important APIs/data structures
Exports `intel_pxp_init/fini()`, `intel_pxp_start/end()`, `intel_pxp_init_hw/fini_hw()`, `intel_pxp_get_readiness_status()`, `intel_pxp_key_check()`, and `intel_pxp_invalidate()`. Main state is `struct intel_pxp`, especially `ctrl_gt`, `ce`, `arb_is_valid`, `key_instance`, and backend fields.

## Control flow
Init selects a control GT for full protected content or backend-only HuC usage, allocates `i915->pxp`, creates a pinned VCS context for full PXP, then initializes either GSC-CS or TEE transport. Start waits for dependencies, queues/executes teardown-restart if needed, and checks `arb_is_valid`. End synchronously tears down the session, disables HW, and drops runtime PM.

## Dependencies
Depends on GT/engine/context helpers, runtime PM, PXP session/IRQ/backend modules, KCR registers, HuC/GSC firmware status, and GEM context APIs.

## Integration points
Called by driver init/fini, power management, UAPI readiness queries, protected object key checks, and context invalidation paths. Backends are `intel_pxp_gsccs` for GSC engines and `intel_pxp_tee` for MEI component transport.

## Risks
Backend readiness is asynchronous, so callers must honor readiness status. Session validity is software-tracked because hardware session-in-play does not imply current keys are valid. Invalidation races with execbuf are mitigated by fast context banning.

## Test/build signals
Requires `CONFIG_DRM_I915_PXP` for real support. Runtime logs report initialized support, unavailable firmware/backend, teardown timeouts, and platform configuration failures reflected through readiness.
