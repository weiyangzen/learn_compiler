# Research: sources/linux/drivers/scsi/arm/msgqueue.h

## Purpose
Declares the fixed-size SCSI message queue data structures and public functions shared by legacy ARM SCSI controller drivers.

## Important APIs/Data Structures
`struct message` stores up to eight message bytes, a length, and a `fifo` position used by FAS216 rejection tracking. `struct msgqueue_entry` wraps a message plus a next pointer. `NR_MESSAGES` is four. `MsgQueue_t` contains active queue head `qe`, free-list head `free`, and the embedded entry pool. Public prototypes cover initialization, cleanup, total length, indexed retrieval, variadic append, and flushing.

## Control Flow
The header itself has no executable logic. Callers initialize a `MsgQueue_t`, append one or more SCSI messages before selection or message-out phases, retrieve messages in order while loading controller FIFOs, and flush the queue when messages have been accepted, rejected, or a command resets/disconnects.

## Dependencies
No external headers are included here. It expects standard C types to be available from the including source and is implemented by `msgqueue.c`.

## Integration Points
Included by `acornscsi.h` and `fas216.h`, making message queues part of both `AS_Host` and `FAS216_Info`. The queue is central to IDENTIFY/tag messages, abort/reset messages, SDTR negotiation, message reject responses, and parity/error recovery.

## Risks
The storage limits are small and unchecked at the header contract level: four queued messages, eight bytes per message. The variadic `msgqueue_addmsg()` signature offers no compile-time payload validation. The `fifo` field has meaning only for consumers that set it correctly after loading hardware FIFOs.

## Test/Build Signals
Build signals include clean inclusion from both AcornSCSI and FAS216 paths. Runtime signals include correct message ordering, no overflow of the fixed entry pool, and successful reuse after flush.
