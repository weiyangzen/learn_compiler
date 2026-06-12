# Research: sources/linux/drivers/s390/char/monwriter.c

## Purpose
Implements `/dev/monwriter`, a misc character device for writing z/VM APPLDATA monitor records from userspace.

## Important APIs/Data Structures
`struct mon_private` tracks partially received headers/data, a list of active monitor buffers, and a per-file mutex. `struct mon_buf` stores a `monwrite_hdr`, data buffer, list node, and whether the diagnostic has already been issued. Core helpers are `monwrite_diag()`, `monwrite_new_hdr()`, and `monwrite_new_data()`.

## Control Flow
Open allocates per-file state and initializes header parsing. Writes are parsed as a stream of `struct monwrite_hdr` followed by payload bytes. New interval/config records allocate or reuse buffers, start diagnostics once data arrives, and remain active until stop or close. Event records are sent and freed immediately. Close stops active non-event records and frees all buffers.

## Dependencies
Depends on z/VM detection, APPLDATA assembly interface, misc devices, user-copy, mutexes, and `asm/monwriter.h` command definitions.

## Integration Points
Exposes `/dev/monwriter`; userspace writes structured APPLDATA records. The `max_bufs` module parameter bounds active sample/config buffers.

## Risks
Global `mon_buf_count` is not protected by a global lock across files, while per-file list updates use only file-local mutexes. Incorrect user stream framing resets parser state and returns errno. DMA allocation size is limited by `MONWRITE_MAX_DATALEN`.

## Test/Build Signals
Build requires APPLDATA and monwriter ABI headers. Runtime signals are `-ENODEV` outside z/VM, `-ENOSPC` at buffer limit, APPLDATA diagnostic return conversion, and clean stop records on close.
