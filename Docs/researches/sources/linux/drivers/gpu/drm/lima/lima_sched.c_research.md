# Research: sources/linux/drivers/gpu/drm/lima/lima_sched.c

## Purpose
Implements Lima's DRM GPU scheduler glue, job fence allocation, runtime PM transitions, task submission, timeout/error recovery, and scheduler pipe lifecycle.

## Important APIs/Data Structures
Key APIs include `lima_sched_task_init()`, `lima_sched_context_init()`, `lima_sched_context_queue_task()`, `lima_sched_pipe_init()`, `lima_sched_pipe_task_done()`, and slab init/fini helpers. Important structures are the private `struct lima_fence`, `struct lima_sched_task`, and `struct lima_sched_pipe` callbacks from `lima_sched.h`.

## Control Flow
Task setup duplicates BO pointers, refs GEM objects, initializes a `drm_sched_job`, arms it, and refs the VM. Queueing traces the submit and pushes the job to the DRM scheduler. `lima_sched_run_job()` creates a pipe fence, resumes the GPU with runtime PM, switches MMU VM context, flushes L2 caches, validates the task, starts callbacks, and returns the fence. Completion and recovery paths signal fences, finish tasks, reset state, and let DRM scheduling continue.

## Dependencies
Depends on DRM GPU scheduler, DMA fences, runtime PM, devfreq, Lima VM/MMU/L2/GEM helpers, workqueues, RCU, and tracepoints. It relies on pipe-specific callbacks supplied by GP/PP code through `struct lima_sched_pipe`.

## Integration Points
This file bridges userspace job submission and hardware execution. It integrates with BO lifetime management, VM switching, interrupt-driven task completion, GPU reset recovery, and scheduler timeout handling.

## Risks
Fence lifetime is delicate because IRQ completion can consume fences quickly; the code takes an extra reference before starting hardware. Recovery and PM error paths must leave current task, VM, and fence state coherent. A bad task validation callback or missed completion can leak PM references or stall the scheduler.

## Test/Build Signals
Build signals are successful Lima compilation against DRM scheduler APIs. Runtime signals include trace events `lima_task_submit` and `lima_task_run`, successful fence completion, no scheduler timeout spam, and stable suspend/resume behavior under GPU load.
