# Research: sources/linux/drivers/scsi/arm/msgqueue.c

## Purpose
Implements a small fixed-capacity queue for outgoing SCSI message bytes used by the AcornSCSI and FAS216 drivers.

## Important APIs/Data Structures
The implementation operates on `MsgQueue_t`, `struct msgqueue_entry`, and `struct message` from `msgqueue.h`. Internal helpers `mqe_alloc()` and `mqe_free()` manage a free list over the statically embedded entry array. Public functions are `msgqueue_initialise()`, `msgqueue_free()`, `msgqueue_msglength()`, `msgqueue_getmsg()`, `msgqueue_addmsg()`, and `msgqueue_flush()`, all exported as module symbols.

## Control Flow
Initialization links the fixed entry array into the free list and clears the active queue. Adding a message allocates one entry, copies `length` variadic bytes into `msg.msg[]`, initializes length/FIFO metadata, and appends it to the queue tail. Length queries walk active entries and sum message lengths. Lookup walks to the requested zero-based message index. Flush walks the active queue, returns each entry to the free list, and clears the queue head.

## Dependencies
Depends on Linux module/kernel headers and the local `msgqueue.h`. It uses `va_list` semantics through kernel headers and exports symbols for use by separate driver modules.

## Integration Points
Used by `acornscsi.c` and `fas216.c` to build IDENTIFY, tag, abort, SDTR, message reject, and parity/error message sequences. FAS216 also records each message's FIFO position for later `MESSAGE_REJECT` correlation.

## Risks
Capacity is fixed at `NR_MESSAGES` entries and each message has an eight-byte payload array; callers must keep messages within those constraints. `msgqueue_addmsg()` does not validate `length <= sizeof(msg.msg)`. `msgqueue_free()` is a no-op because storage is embedded, so callers must use `msgqueue_flush()` to clear active messages. No locking is provided; callers must serialize access in their host state machines.

## Test/Build Signals
Build signals are exported symbols resolving for the SCSI drivers. Unit-style checks should cover initialization, append order, total length, indexed lookup, capacity exhaustion, flush reuse, and extended-message payload lengths used by SDTR.
