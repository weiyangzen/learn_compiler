# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp.c

## Purpose
Implements Protected Xe Path (PXP) device support: capability detection, initialization, readiness reporting, session start/termination, IRQ-driven invalidation, runtime PM integration, protected queue tracking, BO key instance assignment, and suspend/resume handling.

## Important APIs/Data Structures
- `xe_pxp_is_supported()` gates support on `xe->info.has_pxp` and `CONFIG_INTEL_MEI_GSC_PROXY`.
- `xe_pxp_get_readiness_status()` returns the uAPI-compatible readiness status used by query code.
- `xe_pxp_init()` allocates and wires `struct xe_pxp`, KCR enablement, workqueue, completions, queue list, and execution resources.
- `xe_pxp_exec_queue_set_type()`, `xe_pxp_exec_queue_add()`, and `xe_pxp_exec_queue_remove()` manage PXP participation for exec queues.
- `xe_pxp_key_assign()`, `xe_pxp_bo_key_check()`, and `xe_pxp_obj_key_check()` associate protected BOs with the current key instance.
- `enum xe_pxp_status` from `xe_pxp_types.h` drives the lifecycle state machine.

## Control Flow
Initialization exits early unless PXP, a single tile media GT, GSCCS, HuC, and GSC firmware requirements are present. Once initialized, callers ask readiness, start the default HWDRM arb session if needed, and then add protected queues under a runtime PM reference. Termination requests arrive through `xe_pxp_irq_handler()`, are serialized on the ordered workqueue, invalidate all protected queues, emit hardware/firmware termination, and complete state transitions. Suspend waits for activation/termination, invalidates live queues when needed, marks PXP suspended, and resume re-enables KCR and marks the session as needing termination.

## Dependencies
Depends on Xe BOs, exec queues, GuC submission, GSC proxy/submission helpers, HuC/GSC firmware state, forcewake, MMIO/KCR registers, runtime PM, DRM managed allocation, and PXP submit helpers.

## Integration Points
Used by query code for `DRM_XE_DEVICE_QUERY_PXP_STATUS`, by exec queue setup/destruction for protected sessions, by display/GEM BO validation through object key checks, by IRQ handling for PXP KCR interrupts, by debugfs for introspection and synthetic termination, and by PM paths around suspend/resume.

## Risks
The key instance checks are intentionally racy because hardware termination can occur at any time; consumers must tolerate protected BO invalidation. The state machine relies on completions, mutexes, and ordered workqueue sequencing; missed completions or unexpected status changes can leave PXP in `XE_PXP_ERROR`. Firmware version, forcewake, and runtime PM failures degrade to disabled or error states.

## Test/Build Signals
PXP coverage requires `CONFIG_INTEL_MEI_GSC_PROXY`, loadable HuC/GSC firmware, a supported integrated single-tile platform with GSCCS, and successful compilation of the Xe DRM driver. Runtime signals include PXP query status, debugfs `pxp/info`, protected queue creation, PXP interrupts, and suspend/resume paths.
