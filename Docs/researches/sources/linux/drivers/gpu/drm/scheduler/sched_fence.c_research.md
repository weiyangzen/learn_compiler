# Research: sources/linux/drivers/gpu/drm/scheduler/sched_fence.c

## Purpose

This file implements `struct drm_sched_fence`, the two-fence abstraction used by the DRM GPU scheduler to represent when a job is scheduled and when it is finished. It handles allocation, initialization, signaling, parent hardware fence tracking, deadline propagation, and lifetime management.

## Important APIs/Data Structures

- Public/internal APIs include `drm_sched_fence_alloc`, `drm_sched_fence_init`, `drm_sched_fence_free`, `drm_sched_fence_scheduled`, `drm_sched_fence_finished`, and exported `to_drm_sched_fence`.
- `sched_fence_slab` is a slab cache for `struct drm_sched_fence`.
- Each scheduler fence owns a `scheduled` DMA fence, a `finished` DMA fence, an optional `parent` hardware fence, a shared spinlock, owner/client metadata, and deadline state.
- DMA fence ops are split into `drm_sched_fence_ops_scheduled` and `drm_sched_fence_ops_finished`; the finished fence supports `.set_deadline`.

## Control Flow

Module initialization creates the slab cache; module exit waits for RCU callbacks and destroys it. A job allocates a zeroed scheduler fence before it is armed. `drm_sched_fence_init()` attaches the scheduler, increments the entity fence sequence, and initializes both DMA fences with adjacent contexts (`entity->fence_context` and `entity->fence_context + 1`).

When a job is submitted to hardware, `drm_sched_fence_scheduled()` stores a reference to the parent fence when present and signals the scheduled fence. When the job completes or fails, `drm_sched_fence_finished()` records an error if needed and signals the finished fence. Releasing the scheduled fence drops the parent reference and RCU-frees the scheduler fence; releasing the finished fence drops the scheduled-fence reference.

Deadline setting on the finished fence records the earliest deadline and forwards it to the parent fence if one is already known, using release/acquire ordering to handle races with parent installation.

## Dependencies

The file depends on Linux slab, RCU, module, and wait/sched headers, DMA fence primitives, and the public scheduler types in `drm/gpu_scheduler.h`. It is coupled to entity fence contexts and scheduler names provided by `sched_entity.c` and `sched_main.c`.

## Integration Points

`sched_main.c` allocates and arms scheduler fences for jobs, signals scheduled/finished states, and attaches hardware fences returned by backend `run_job()`. `sched_entity.c` uses scheduled/finished fences for dependency pipelining, last-scheduled tracking, and kill cleanup. External DRM drivers and reservation objects usually observe the `finished` fence as the job completion fence.

## Risks

Fence lifetime and reference ordering are the main risks. The scheduled fence release owns RCU freeing for the enclosing object, while the finished fence release drops the extra scheduled reference. Misordered puts can cause leaks or use-after-free. Parent deadline propagation is explicitly race-sensitive and relies on memory barriers. `drm_sched_fence_free()` is only valid before initialization; calling it later is warned and unsafe.

## Test/Build Signals

Build coverage comes from `gpu-sched.o`. Runtime signals include correct fence sequencing, successful conversion through `to_drm_sched_fence()`, parent fence deadlines being forwarded, no leaked scheduler fences on job cleanup, and correct error propagation through the finished fence. KUnit and driver tests should exercise pre-arm cleanup, normal completion, run-job errors, parentless jobs, and deadline-setting races.
