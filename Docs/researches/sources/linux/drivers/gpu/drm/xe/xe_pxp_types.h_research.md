# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp_types.h

## Purpose
Defines PXP state structures and lifecycle enum values shared across PXP implementation, submit helpers, and debugfs.

## Important APIs/Data Structures
- `enum xe_pxp_status` models error, termination, start, active, and suspended states.
- `struct xe_pxp_gsc_client_resources` contains GSC host session handle, VM, queue, shared BO, map slices, and message sizes.
- `struct xe_pxp` holds device/GT pointers, VCS resources, GSC resources, IRQ workqueue state, state mutex/completions, protected queue list, and key instance counters.

## Control Flow
The file itself has no functions, but its fields are the state read and mutated by PXP init, IRQ work, queue add/remove, key validation, and PM callbacks.

## Dependencies
Includes Linux completion, iosys-map, mutex, spinlock, type, and workqueue headers. Forward-declares Xe core objects.

## Integration Points
Included by `xe_pxp.c`, `xe_pxp_submit.c`, and `xe_pxp_debugfs.c`; `struct xe_device` stores a pointer to `struct xe_pxp`.

## Risks
`key_instance` is expected not to wrap and there is no wrap handling. Correct locking is split: `mutex` protects status, `queues.lock` protects list membership, and IRQ events are protected by `xe->irq.lock`.

## Test/Build Signals
Build coverage checks layout consumers. Runtime validation comes indirectly through PXP activation, termination, suspend/resume, and debugfs state reads.
