# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/srq.c

## Purpose
This file implements minimal Shared Receive Queue table support for Chelsio T6. It allocates SRQ bookkeeping and decodes firmware CPL SRQ table read replies into a software `struct srq_entry`.

## Important APIs/Data Structures
- `t4_init_srq(int srq_size)` allocates and initializes `struct srq_data`.
- `do_srq_table_rpl()` handles `struct cpl_srq_table_rpl` responses, validates status, extracts the SRQ index and fields, stores them into the caller-selected `entryp`, and completes the pending wait.
- `struct srq_data` and `struct srq_entry` are declared in `srq.h`.

## Control Flow
Initialization allocates `struct srq_data`, records the table size, initializes a completion used for synchronous request/reply flow, and initializes a mutex for serialized SRQ data access. Reply handling obtains the SRQ index from the CPL TID field, checks that the status is `CPL_CONTAINS_READ_RPL`, logs an error otherwise, and on success fills the currently active `s->entryp` with validity, index, PDID, queue length, queue base, current MSN, and maximum MSN. It always calls `complete(&s->comp)` so the waiting request path can resume after success or failure.

## Dependencies
- Local headers `cxgb4.h`, `t4_msg.h`, and `srq.h`.
- Firmware/CPL field macros including `GET_TID`, `TID_TID_G`, `CPL_CONTAINS_READ_RPL`, `SRQT_PDID_G`, `SRQT_QLEN_G`, and `SRQT_QBASE_G`.
- Kernel allocation, completion, mutex, endian conversion, and device logging helpers.

## Integration Points
- The adapter stores this state at `adap->srq`; reply handling assumes it is initialized and that `entryp` points to caller-owned storage for the in-flight read.
- Request-side code outside this file is expected to set `entryp`, send the SRQ table request, wait with `SRQ_WAIT_TO`, and hold `srq_data.lock` as needed.
- Firmware event/CPL dispatch must call `do_srq_table_rpl()` for SRQ table replies.

## Risks
- `do_srq_table_rpl()` dereferences `s->entryp` on success without a local null check, so callers must set it before issuing a read.
- `struct srq_entry.idx` is `u8` while the decoded TID index is `unsigned int`; this is safe only if the SRQ table size remains within 8-bit range.
- Failure replies only log and complete. The target entry is not explicitly invalidated in the failure path unless the caller initialized it that way.
- Synchronization depends on external use of `srq_data.lock`; this file does not lock around `entryp`.

## Test/Build Signals
- Build coverage verifies the T6 CPL structures and SRQ field macros match current firmware headers.
- Runtime validation should check both successful table-read decoding and non-`CPL_CONTAINS_READ_RPL` status logging.
- Timeout behavior is governed by `SRQ_WAIT_TO` in the header and should be tested in the request path that waits on `s->comp`.
