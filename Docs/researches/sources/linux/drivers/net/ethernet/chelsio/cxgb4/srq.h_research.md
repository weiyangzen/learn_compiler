# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/srq.h

## Purpose
This header defines the cxgb4 Shared Receive Queue software data structures and declares initialization and CPL reply handling for SRQ table reads.

## Important APIs/Data Structures
- `SRQ_WAIT_TO` defines a five-second wait timeout for SRQ request/reply flows.
- `struct srq_entry` stores one decoded SRQ table row: validity, index, protection-domain ID, queue length, current MSN, maximum MSN, and queue base.
- `struct srq_data` stores SRQ table size, a pointer to the entry being filled by the current reply, a completion for reply notification, and a mutex for generic SRQ data serialization.
- Declared APIs: `t4_init_srq(int srq_size)` and `do_srq_table_rpl()`.

## Control Flow
The header has no executable control flow. It defines a simple synchronous-reply contract: code outside this file initializes `srq_data`, selects an `entryp`, sends a firmware SRQ table read, waits up to `SRQ_WAIT_TO`, and lets `do_srq_table_rpl()` fill the entry and complete the wait.

## Dependencies
- Forward declarations for `struct adapter` and `struct cpl_srq_table_rpl`.
- Kernel types such as `u8`, `u16`, `u32`, `struct completion`, and `struct mutex` are expected through the including driver context.

## Integration Points
- Included by `srq.c` and any cxgb4 code that requests SRQ table reads or interprets `struct srq_entry`.
- The fields map directly to CPL SRQ table reply payload fields decoded in `srq.c`.
- The timeout constant shapes caller behavior even though the wait itself is implemented outside this file.

## Risks
- Narrow fields (`u8 idx`, `u8 qlen`) encode assumptions about hardware field widths and table sizing.
- A single `entryp` and completion imply one outstanding SRQ read per `srq_data` object unless external locking enforces stricter sequencing.
- The header exposes mutable internals rather than opaque accessors, so callers can bypass intended locking.

## Test/Build Signals
- Compile checks should verify all including files have the required kernel type definitions in scope.
- Behavioral tests should cover one in-flight request at a time, timeout handling, and correct population of every `struct srq_entry` field.
