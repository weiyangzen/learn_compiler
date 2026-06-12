# Research: sources/linux/drivers/scsi/arm/queue.h

## Purpose

`queue.h` declares the public interface for the ARM/acorn SCSI command queue helper implemented in `queue.c`. It defines the queue container type and the small set of add, remove, probe, and cleanup operations that low-level SCSI host drivers can use without knowing the private queue entry layout.

## Important APIs/Data Structures

- `Queue_t` contains the active list head, free-list head, `spinlock_t queue_lock`, and `alloc`, the base pointer returned by the backing allocation.
- `queue_initialise()` and `queue_free()` manage queue lifetime.
- `queue_add_cmd_ordered()` wraps `__queue_add()` and promotes `REQUEST_SENSE` commands to the head.
- `queue_add_cmd_tail()` appends commands without request-sense ordering.
- `queue_remove()`, `queue_remove_exclude()`, `queue_remove_tgtluntag()`, `queue_remove_all_target()`, `queue_remove_cmd()`, and `queue_probetgtlun()` expose the supported selection modes.

## Control Flow

Consumers initialize a `Queue_t`, enqueue SCSI commands through the macros or direct `__queue_add()`, and dequeue according to host-driver scheduling rules. The header deliberately hides internal queue nodes; callers only pass `Queue_t *`, `struct scsi_cmnd *`, target/lun/tag filters, or exclusion bitmaps. Cleanup calls `queue_free()` after active commands have been drained or otherwise completed.

## Dependencies

The type definition requires `struct list_head` and `spinlock_t` to be visible before inclusion. The prototypes require `struct scsi_cmnd`. This header is normally included from SCSI host driver code that already includes Linux list/spinlock and SCSI command headers, or from `queue.c` after those includes.

## Integration Points

The macros encode a SCSI-specific ordering policy: `REQUEST_SENSE` commands go to the front of the queue. The remove/probe APIs expose SCSI target, LUN, and request-tag concepts without exposing the queue implementation. This makes the helper usable by drivers that need to coordinate pending commands with disconnect/reconnect or error recovery paths.

## Risks

- The header does not include the Linux or SCSI type headers it relies on, so include ordering matters for consumers.
- The `queue_add_cmd_ordered()` macro evaluates `SCpnt` more than once; callers should pass a simple expression.
- `Queue_t.alloc` is a generic `void *`, so lifetime correctness depends on callers using only the provided initializer and free routine.
- Function comments mention references in several return descriptions, but the implementation only returns stored command pointers; ownership semantics must be understood from caller context.

## Test/Build Signals

Build coverage should catch missing type includes in consumers and signature mismatches with `queue.c`. Runtime confidence comes from host-driver tests that enqueue request-sense commands, perform target/lun/tag lookup, and drain queues during abort/reset handling.
