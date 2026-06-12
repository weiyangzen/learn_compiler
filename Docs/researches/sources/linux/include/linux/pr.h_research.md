# Research: sources/linux/include/linux/pr.h

## Purpose
Defines block-device persistent reservation data structures and operation callbacks.

## Important APIs/data structures
`struct pr_keys` stores a generation, key count, and flexible key array for registered reservation keys. `struct pr_held_reservation` records the current reservation key, generation, and type. `struct pr_ops` contains callbacks for register, reserve, release, preempt, clear, read keys, and read reservation operations.

## Control flow
Block-layer or device-specific code supplies `pr_ops`; callers invoke SCSI/NVMe-style reservation operations through the callback table and query current keys/reservations into the provided result structures.

## Dependencies
Includes UAPI persistent reservation type definitions and references `struct block_device`.

## Integration points
Used by block devices that support persistent reservations and higher-level ioctl or management paths that expose reservation control.

## Risks
`pr_read_keys()` may return success while reporting a larger total than the allocated array, requiring caller retry. Reservation key/type semantics must match the underlying transport.

## Test/build signals
Build block drivers implementing `pr_ops`. Runtime tests should cover register/reserve/release/preempt/clear and retry behavior for key-list reads.
