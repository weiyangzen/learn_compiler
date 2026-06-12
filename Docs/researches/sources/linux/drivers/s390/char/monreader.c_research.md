# Research: sources/linux/drivers/s390/char/monreader.c

## Purpose
Implements `/dev/monreader`, a misc character device for reading z/VM `*MONITOR` service records from a shared DCSS segment via IUCV.

## Important APIs/Data Structures
`struct mon_private` stores the IUCV path, a ring of `MON_MSGLIM` message descriptors, read/write indexes, and atomic connection/read counters. `struct mon_msg` stores IUCV message metadata, MCA offset, stream position, and overflow flags. File operations are `mon_open`, `mon_close`, `mon_read`, and `mon_poll`.

## Control Flow
Module init requires `machine_is_vm()`, registers an IUCV handler, validates and loads the configured DCSS segment, and registers the misc device. Open enforces single-user access, allocates message storage, connects to `*MONITOR`, and waits for path completion. IUCV pending messages populate the ring and wake readers. `mon_read()` streams each monitor control element then its record payload from absolute DCSS addresses, replies to IUCV when a message is consumed, and reports overflow as `-EOVERFLOW`.

## Dependencies
Depends on z/VM IUCV, DCSS segment management, EBCDIC conversion, wait queues, misc devices, and user-copy APIs.

## Integration Points
Integrates with the z/VM monitor service name `*MONITOR`, DCSS `MONDCSS` by default, and userspace through `/dev/monreader` plus poll/read semantics.

## Risks
The driver trusts MCA addresses only after range checks against loaded DCSS bounds. Ring overflow is signaled but can drop precise continuity. Single-open enforcement is global.

## Test/Build Signals
Loads only on z/VM with a valid SC-type DCSS. Runtime signals include IUCV connect failures, DCSS load warnings, `poll()` readiness, correct record streaming, and `-EIO` on severed paths.
