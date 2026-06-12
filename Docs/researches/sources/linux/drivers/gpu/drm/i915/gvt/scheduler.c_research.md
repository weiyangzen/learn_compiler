# Research: sources/linux/drivers/gpu/drm/i915/gvt/scheduler.c

## Purpose
`scheduler.c` implements the Intel GVT-g workload scheduler and vGPU submission bridge. It turns guest execlist context descriptors into host `i915_request` objects, validates and shadows guest ring/batch/context state, submits the request through i915 engine contexts, and writes completion state plus virtual events back to the guest.

## Important APIs/Data Structures
- Public entry points include `intel_gvt_init_workload_scheduler()`, `intel_gvt_clean_workload_scheduler()`, `intel_gvt_wait_vgpu_idle()`, `intel_vgpu_setup_submission()`, `intel_vgpu_reset_submission()`, `intel_vgpu_clean_submission()`, `intel_vgpu_select_submission_ops()`, `intel_vgpu_create_workload()`, `intel_vgpu_queue_workload()`, `intel_vgpu_destroy_workload()`, and `intel_vgpu_clean_workloads()`.
- `struct intel_vgpu_workload` is allocated from the per-vGPU workload cache and carries guest context descriptor, ring head/tail/start/control, shadow PPGTT, shadow batch buffers, workaround context, pending events, request pointer, and completion status.
- Each vGPU owns per-engine shadow `intel_context` objects in `vgpu->submission.shadow[]`; these contexts are pinned for workloads and use a shared shadow PPGTT created during submission setup.
- `shadow_context_status_change()` is registered on each engine's `context_status_notifier` and tracks schedule-in/out/preempted transitions for vGPU MMIO ownership and workload activity.

## Control Flow
1. Scheduler initialization creates a wait queue and kthread per engine, then registers context-status notifiers.
2. Submission setup creates a PPGTT and one single-submission shadow context per engine, initializes workload queues, and builds a kmem cache.
3. `intel_vgpu_create_workload()` translates the guest LRCA to a GPA, reads ring context fields, validates ring and workaround-context ranges, prepares the shadow MM, optionally scans/shadows the first queued workload, and pins the shadow context.
4. `intel_vgpu_queue_workload()` appends the workload to the engine queue, kicks scheduling, and wakes the engine thread.
5. The engine kthread calls `pick_next_workload()`, takes runtime PM/forcewake, updates virtual registers, dispatches through `dispatch_workload()`, waits for the request, and completes it.
6. Dispatch allocates an `i915_request`, scans/shadows the ring buffer and batch buffers, populates the shadow context, pins shadow MM, copies the workload into the host ring, prepares shadow batch buffers and WA context, then calls `i915_request_add()`.
7. Completion waits for schedule-out if needed, derives status from request fence errors, writes guest context/ring state back, injects pending virtual events, unpins/releases resources, wakes idle waiters, and requests rescheduling if needed.

## Dependencies
- Uses i915 GT/context/ring/request primitives from `gt/intel_context.h`, `gt/intel_execlists_submission.h`, `gt/intel_lrc.h`, and `gt/intel_ring.h`.
- Uses GVT guest memory helpers such as `intel_gvt_read_gpa()`, `intel_gvt_write_gpa()`, `intel_vgpu_gma_to_gpa()`, shadow PPGTT helpers, command scanning helpers, MMIO switch helpers, and virtual event injection.
- Uses runtime PM and forcewake for safe hardware access while dispatching or updating state.
- Depends on `sched_policy.h` for scheduling kicks and service requests.

## Integration Points
- Called from vGPU lifecycle code in `vgpu.c` during create, reset, deactivate, release, and destroy.
- The submission interface is selected through `intel_vgpu_select_submission_ops()`, currently mapping `INTEL_VGPU_EXECLIST_SUBMISSION` to `intel_vgpu_execlist_submission_ops`.
- Shadow context schedule notifications integrate with the host engine context-status notifier chain to switch render MMIO between host and vGPU ownership.
- The workload scanner and shadow batch handling integrate with GVT command parser paths outside this file.

## Risks
- Guest-supplied addresses, ring lengths, and context pages must be validated before host submission; failures here can corrupt host state or expose privileged GPU access.
- The file has dense lifetime coupling among `i915_request`, pinned contexts, shadow MM pin counts, batch-buffer VMAs, and WA-context objects; error paths must release in the reverse order.
- `set_dma_address()` directly overwrites scatterlist DMA addresses and is explicitly marked as questionable, so changes around PPGTT root replacement are high risk.
- Scheduler locking spans `gvt->sched_lock`, `vgpu->vgpu_lock`, wait queues, atomics, and notifier callbacks; deadlocks or missed wakeups can leave a vGPU permanently busy.
- Reset paths deliberately skip guest interrupt injection on failed workloads; changing status handling can affect guest hang detection.

## Test/Build Signals
- Build coverage should include `CONFIG_DRM_I915_GVT` with execlist submission enabled and all engines present on supported platforms.
- Useful runtime signals are successful vGPU create/destroy, guest boot, GPU workload execution, reset paths, and absence of stuck waits in `intel_gvt_wait_vgpu_idle()`.
- Error-path tests should exercise invalid LRCA, invalid ring buffer range, invalid WA context range, command scan failures, request allocation failure, and GPU hang/fence `-EIO`.
- Tracing/debug logs under GVT scheduler paths can confirm workload queueing, dispatch, completion, and MMIO-owner switches.
