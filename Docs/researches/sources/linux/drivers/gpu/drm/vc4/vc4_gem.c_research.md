# Research: sources/linux/drivers/gpu/drm/vc4/vc4_gem.c

## Purpose

`vc4_gem.c` implements VC4 Gen4 V3D command submission, job scheduling, hang detection/recovery, fence attachment, wait ioctls, hang-state capture, GEM madvise handling, and GEM scheduler initialization/destruction. It is the render-side complement to the display component code.

## Important APIs and Data Structures

- `struct vc4_exec_info` is the per-submission job object, defined in `vc4_drv.h`, holding BO references, validated command-list BO, shader/uniform validation state, binner/render command addresses, sequence number, fence, perfmon reference, and cleanup lists.
- `struct vc4_hang_state` stores a userspace hang-state snapshot plus retained BO references for later `VC4_GET_HANG_STATE`.
- Public entry points include `vc4_gem_init()`, `vc4_submit_cl_ioctl()`, `vc4_wait_seqno_ioctl()`, `vc4_wait_bo_ioctl()`, `vc4_wait_for_seqno()`, `vc4_submit_next_bin_job()`, `vc4_submit_next_render_job()`, `vc4_move_job_to_render()`, `vc4_job_handle_completed()`, and `vc4_gem_madvise_ioctl()`.
- Job queues live in `vc4_dev`: `bin_job_list`, `render_job_list`, and `job_done_list`, protected by `job_lock`.
- Fences use `struct vc4_fence` and `vc4_fence_ops`; BO dependencies are attached through DMA reservation objects.

## Control Flow

`vc4_gem_init()` allocates a DMA fence context, initializes job lists and locks, sets up hangcheck timer/work and job-done work, initializes power and purgeable locks, and registers a managed destroy action. Destruction warns if jobs are still outstanding, drops the binner BO, and frees saved hang state.

`vc4_submit_cl_ioctl()` validates Gen4/V3D availability, checks flags and padding, allocates `vc4_exec_info`, powers up V3D, looks up submitted BO handles, increments BO use counts, optionally resolves a perfmon, waits on an input syncobj fence unless it is from the same VC4 fence context, copies and validates the binning command list if present, builds the render command list, reserves BO objects, resolves an output syncobj, clears stack-only args from the job, and queues the job.

`vc4_queue_submit()` allocates and initializes a `vc4_fence`, increments `emit_seqno`, attaches fences to read/write BO reservations, moves the job to the bin queue, and starts binning immediately if queue and perfmon ordering allow it. `vc4_submit_next_bin_job()` flushes caches, starts perfmon if needed, submits CT0 binning commands, or moves jobs with no binning work directly to render. `vc4_submit_next_render_job()` flushes texture caches and starts CT1 render commands. Completed jobs are moved to `job_done_list` by interrupt-side code outside this file and freed by `vc4_job_done_work()` through `vc4_complete_exec()`.

Hangcheck periodically reads CT0/CT1 current addresses. If active jobs make progress, it rearms itself; if not, it schedules reset work. Reset work saves a hang-state snapshot of active jobs and V3D registers, then runtime-PM cycles V3D power, resets IRQ state, and rearms hangcheck.

Wait ioctls either wait for a global sequence number with timeout accounting or wait on a BO reservation. Madvise toggles user BO purgeability, manages the driver's purgeable pool when use counts permit, reports whether storage was retained, and rejects unsupported or imported BOs.

## Dependencies

The file depends on Linux module/platform/runtime PM/device/IO/signal and DMA fence array headers, DRM exec reservation locking, DRM printer/debug, and syncobj APIs. Internal dependencies include VC4 UAPI structs, V3D register macros, tracepoints, BO allocation/use-count/purge helpers, command validators (`vc4_validate_bin_cl()`, `vc4_validate_shader_recs()`, `vc4_get_rcl()`), V3D PM/binner helpers, perfmon helpers, IRQ reset, and `vc4_fence_ops`.

## Integration Points

- `vc4_drv.c` exposes render ioctls and calls `vc4_gem_init()` for Gen4 devices only.
- IRQ handling outside this file advances queue state and schedules `job_done_work`; this file provides the submit-next and completion cleanup routines it calls.
- BO code supplies allocation, cache, purgeable-pool, use-count, and GEM object behavior.
- Syncobj and reservation-object integration exposes job fences to userspace and to other DRM/DMA consumers.
- Hang-state ioctl exposes captured BO handles and V3D register addresses to privileged userspace after a detected hang.

## Risks

This file has tight concurrency requirements around `job_lock`, BO reservation locks, workqueue cleanup, and hangcheck timer/reset ordering. Error paths after partial BO lookup must balance GEM object refs, BO use counts, V3D PM refs, perfmon refs, binner BO refs, fences, syncobj refs, and temporary BOs. Hang-state capture intentionally cannot guarantee BO content consistency after userspace resumes using the BOs. Same-context input sync fences are skipped based on in-order ioctl submission; breaking ordering assumptions would make that unsafe. The code is guarded against Gen5+ use and returns `-ENODEV` when accidentally reached on newer generations.

## Test and Build Signals

Build signals include successful compilation with DRM exec, syncobj, DMA fence, tracepoint, and VC4 validator APIs. Runtime signals include successful `VC4_SUBMIT_CL`, seqno and BO waits honoring timeouts, out-sync fences signaling, no leaked V3D PM references after failed submissions, hangcheck reset and `VC4_GET_HANG_STATE` behavior on forced hangs, and madvise transitions correctly updating purgeable pool statistics.
