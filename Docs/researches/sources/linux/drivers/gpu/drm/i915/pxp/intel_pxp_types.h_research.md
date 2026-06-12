# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_types.h

## Purpose
Defines the central `struct intel_pxp` state shared across all PXP modules.

## Important APIs/data structures
`struct intel_pxp` stores the controlling GT, platform config failure flag, KCR base, GSC-CS resources, MEI component state, kernel PXP context, arb-session mutex/status, key instance, TEE mutex, stream command buffer, invalidation flags, IRQ state, completion, work item, and event bitmask.

## Control flow
No executable control flow, but the event bit definitions drive session worker behavior: termination request, termination complete, invalidation required, and IRQ-origin marker.

## Dependencies
Includes completion, mutex, types, and workqueue headers. Forward declares context, GT, component, and i915 private types.

## Integration points
Included by every PXP C file to share lifecycle state. Fields are written by core init/fini, backends, IRQ handler, PM hooks, and session worker.

## Risks
Several fields are protected by different locks: `tee_mutex`, `arb_mutex`, GT IRQ lock, and completion/workqueue ordering. Misusing those ownership rules can race component binding, session validity, or event handling.

## Test/build signals
Runtime symptoms of state misuse include stale `arb_is_valid`, leaked resources in `gsccs_res` or `stream_cmd`, stuck `termination` completions, and incorrect readiness status.
