# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp_submit.c

## Purpose
Implements PXP-specific GPU submissions: allocation of kernel VCS and GSCCS resources, inline VCS session termination, and GSC firmware HECI messages for session initialization and invalidation.

## Important APIs/Data Structures
- `xe_pxp_allocate_execution_resources()` and `xe_pxp_destroy_execution_resources()` manage VCS and GSC execution resources.
- `xe_pxp_submit_session_termination()` emits VCS commands for inline PXP termination.
- `xe_pxp_submit_session_init()` sends GSC PXP INIT_SESSION.
- `xe_pxp_submit_session_invalidation()` sends GSC stream key invalidation.
- `struct xe_pxp_gsc_client_resources` carries VM, exec queue, BO, batch, and message maps.

## Control Flow
Resource allocation first creates a permanent kernel VCS queue and GGTT BO, then creates a GSC VM, pinned mapped BO, binding, and permanent GSCCS queue. Termination writes MFX/MI commands into the VCS BO, submits a scheduler job, and waits for its fence. GSC message submission builds a HECI batch, writes GSC headers and payloads, submits on GSCCS, retries while firmware reports pending proxy work, validates the output header, and copies replies back to stack structures.

## Dependencies
Depends on Xe BO/VM/exec queue/scheduler helpers, GSC submit/header helpers, PXP command ABI headers, MFX/MI/GSC instruction definitions, DMA fences, and DRM Xe uAPI session constants.

## Integration Points
Called by `xe_pxp.c` during initialization, PXP start, hardware termination, and firmware invalidation. It integrates with scheduler job creation and ring ops via kernel-owned queues.

## Risks
Firmware pending retry is bounded to roughly two seconds; slow proxy communication can fail session setup. Message size assumptions currently rely on only small PXP commands fitting in a page. Fence waits use one-second timeouts. Resource cleanup must mirror partial allocation paths to avoid pinned BO or queue leaks.

## Test/Build Signals
Requires compiling with PXP/GSC command ABIs and exercising PXP start/termination on hardware with GSCCS and VCS. Observable failures appear as GSC reply validation errors, firmware status logs, or termination fence timeouts.
