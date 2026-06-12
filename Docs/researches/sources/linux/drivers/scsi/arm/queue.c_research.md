# Research: sources/linux/drivers/scsi/arm/queue.c

## Purpose

`queue.c` implements a small exported SCSI command queue library for ARM/acorn SCSI host drivers. It stores `struct scsi_cmnd *` entries in a fixed-size private pool, protects the queue with a spinlock, and provides targeted removal helpers used by low-level drivers during dispatch, disconnect/reconnect, abort, and device reset handling.

## Important APIs/Data Structures

- `QE_t` is the internal queue node: Linux `list_head`, a `struct scsi_cmnd *`, and debug-only magic state.
- `NR_QE` fixes the queue pool at 32 entries.
- `queue_initialise()` initializes queue lists, the spinlock, and a `kmalloc_objs(QE_t, NR_QE)` backing pool.
- `__queue_add()` moves a free node into the active queue, either at head or tail.
- `queue_remove()`, `queue_remove_exclude()`, `queue_remove_tgtluntag()`, `queue_remove_cmd()`, `queue_remove_all_target()`, and `queue_probetgtlun()` are the exported active-queue query/removal operations.
- `EXPORT_SYMBOL()` exposes the helpers to other SCSI driver objects.

## Control Flow

Initialization creates a free list containing every preallocated `QE_t`. Adding a command takes the queue lock, fails if the free list is empty, removes one entry from `free`, marks it used, stores the `scsi_cmnd`, then links it into `head`. `REQUEST_SENSE` commands can be placed at the front through the macro in `queue.h`.

Removal flows all converge on `__queue_remove()`, which unlinks an active node, marks it free, puts it back on `queue->free`, and returns the command pointer. The public removal functions differ only in selection criteria: first command, first command not covered by a target/lun exclusion bitmap, exact target/lun/tag, exact command pointer, or all commands for one target. `queue_probetgtlun()` scans without removal.

## Dependencies

This file depends on core kernel list, slab, spinlock, and module APIs plus SCSI mid-layer types from `scsi_cmnd.h`, `scsi_device.h`, `scsi_eh.h`, and `scsi_tcq.h`. It includes the local public interface `queue.h`.

## Integration Points

The exported symbols allow low-level SCSI host drivers to maintain a private pending-command queue while still using SCSI mid-layer command objects. It inspects `SCpnt->device->id`, `SCpnt->device->lun`, command opcode, and request tag via `scsi_cmd_to_rq()`, so it bridges driver queue management with SCSI target addressing and block-layer request tagging.

## Risks

- `queue_remove_all_target()` removes list entries inside `list_for_each()` using the current iterator. That pattern is unsafe if more than one matching entry can exist because deletion invalidates the iterator; `list_for_each_safe()` would be the normal pattern.
- Capacity is fixed at 32 nodes. `__queue_add()` silently returns 0 when exhausted, so callers must handle backpressure correctly.
- The target/lun exclusion bitmap uses `id * 8 + (lun & 0x7)`, so it only distinguishes eight LUN bits per target.
- Debug magic catches double-use or free-list corruption only when `DEBUG` is enabled in this file.

## Test/Build Signals

There are no local unit tests. Useful build signals are successful compilation of this object with the ARM SCSI drivers that include `queue.h`, no modpost export issues, and SCSI error-path testing that exercises target/lun removal, abort cleanup, and queue exhaustion.
