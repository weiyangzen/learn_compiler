# Research: sources/linux/include/linux/bsg.h

## Purpose
Declares the generic BSG device registration interface that binds request queues to SCSI generic v4 and io_uring command entry points.

## Important APIs/Data Structures
`bsg_sg_io_fn` handles `sg_io_v4` requests. `bsg_uring_cmd_fn` handles io_uring commands. `bsg_register_queue()` creates a `struct bsg_device` for a request queue, and `bsg_unregister_queue()` removes it.

## Control Flow
A subsystem registers a request queue with callbacks and a parent device. BSG core routes userspace operations to the provided callbacks and later unregisters the queue during teardown.

## Dependencies
Includes `uapi/linux/bsg.h` for userspace-visible structures and forward declares `request_queue`, `device`, `io_uring_cmd`, and `bsg_device`.

## Integration Points
Bridges block queues with `/dev/bsg/*` style SG_IO access and io_uring passthrough handling.

## Risks
The callbacks receive `open_for_write` and timeout/issue flags that must be honored to preserve permissions and command semantics. Registration lifetime must match queue lifetime.

## Test/Build Signals
Build checks callback prototypes. Runtime signals include successful BSG node creation, SG_IO command completion, io_uring passthrough behavior, and clean unregister on device removal.
