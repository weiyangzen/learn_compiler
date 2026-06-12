# Research: sources/linux/drivers/gpu/drm/xe/xe_gpu_scheduler_types.h

## Purpose
`xe_gpu_scheduler_types.h` defines Xe's lightweight extension around the DRM GPU scheduler.

## Important APIs/data structures
`struct xe_sched_msg` is a backend-defined message with a list link, opaque private data, and opcode. `struct xe_sched_backend_ops` contains the `process_msg()` callback. `struct xe_gpu_scheduler` embeds `struct drm_gpu_scheduler`, stores Xe backend ops, a message list, spinlock, and work item. It aliases `xe_sched_entity` and `xe_sched_policy` to DRM scheduler types.

## Control flow
The file is declarative. Runtime code in `xe_gpu_scheduler.c` appends/removes messages from `msgs`, protects them with `msg_lock`, and dispatches `process_msg()` from `work_process_msg`.

## Dependencies
It includes `drm/gpu_scheduler.h` for the embedded base scheduler and aliased types.

## Integration points
Submission backends embed or allocate `struct xe_gpu_scheduler` when they need DRM scheduling plus Xe in-band message handling.

## Risks
Message lifetime is backend-owned. Since `process_msg()` can block and must free dynamic messages when appropriate, each backend must define clear ownership for `private_data`.

## Test/build signals
Build coverage is scheduler backend compilation. Runtime signals include message processing order and correct stop/start behavior through the wrapper.
