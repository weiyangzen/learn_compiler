# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.c

## Purpose
Implements the PXP backend that communicates with GSC firmware through GSC-CS HECI command submission on platforms with a GSC engine.

## Important APIs/data structures
Exports `intel_pxp_gsccs_init/fini()`, `intel_pxp_gsccs_create_session()`, `intel_pxp_gsccs_end_arb_fw_session()`, and `intel_pxp_gsccs_is_ready_for_sessions()`. Uses `pxp->gsccs_res` for host session handle, GSC context, packet VMA, batch VMA, and CPU mappings.

## Control flow
Init allocates pinned/mapped packet and batch buffers, creates a GSC engine context, seeds a host session handle, and initializes PXP HW under runtime PM. Message send builds a GSC MTL header, submits a non-priv HECI packet, validates reply marker/status, handles pending replies by retrying with firmware message handle, and copies output payload.

## Dependencies
Depends on internal GEM objects, i915 VM/VMA pinning, GSC firmware HECI submit helpers, PXP command interfaces 4.2/4.3, HuC/GSC readiness checks, random bytes, runtime PM, and DRM logging.

## Integration points
Selected by `intel_pxp.c` when `HAS_ENGINE(ctrl_gt, GSC0)` is true. Session code uses it for arb session create and firmware stream-key invalidation.

## Risks
Pinned resource allocation and cleanup must stay balanced. Pending firmware operations can take up to the retry budget. Platform config firmware errors permanently set `platform_cfg_is_bad` for readiness reporting.

## Test/build signals
Initialization failures return allocation/context errors. Runtime diagnostics include failed GSC submit, invalid validity marker, reply status errors, pending retry exhaustion, and firmware status logging.
