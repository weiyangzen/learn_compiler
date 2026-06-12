# Research: sources/linux/include/linux/bsg-lib.h

## Purpose
Declares the block SCSI generic helper library interface used by transport and driver code to expose request/reply jobs through a request queue.

## Important APIs/Data Structures
`struct bsg_buffer` describes a scatterlist payload. `struct bsg_job` carries device context, reference count, timeout, request/reply buffers, bidirectional request data, result, received length, and driver-private storage. Key functions are `bsg_setup_queue()`, `bsg_remove_queue()`, `bsg_job_done()`, `bsg_job_get()`, and `bsg_job_put()`.

## Control Flow
Drivers create a queue with a job callback and optional timeout callback. The block layer dispatches a populated `bsg_job`; the driver completes it through `bsg_job_done()` and releases references through the job refcount helpers.

## Dependencies
Includes `linux/blkdev.h` and forward declares block, request, device, scatterlist, and queue types.

## Integration Points
Connects low-level storage transports with the block request queue infrastructure and BSG user interfaces.

## Risks
Drivers must set `reply_len` to the actual reply size, manage bidirectional payloads correctly, and avoid completing or freeing jobs while references remain.

## Test/Build Signals
Compile coverage checks callback signatures. Runtime testing should exercise queue setup/removal, timeout, unidirectional and bidirectional payloads, completion result propagation, and reference lifetime.
