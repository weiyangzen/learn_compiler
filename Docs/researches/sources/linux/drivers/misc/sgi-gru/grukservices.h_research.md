# Research: sources/linux/drivers/misc/sgi-gru/grukservices.h

## Purpose

This header declares the kernel-facing GRU service API for message queues, remote GPA access, and async GRU resource reservations. It is the contract used by other kernel subsystems that need GRU-assisted cross-partition communication without managing GRU contexts directly.

## Important APIs/Data Structures

- `struct gru_message_queue_desc` stores a queue virtual address, queue global physical address, cache-line count, and interrupt routing fields.
- `gru_create_message_queue()` initializes caller-provided contiguous, cacheline-aligned memory as a GRU message queue.
- `gru_send_message_gpa()`, `gru_get_next_message()`, and `gru_free_message()` provide send/receive cursor management.
- `MQE_*` constants define public send status values, including congestion, full queue, unexpected CB error, page overflow, and internal resource failure.
- `gru_read_gpa()` and `gru_copy_gpa()` expose remote/global physical memory operations.
- Async APIs reserve, lock, wait on, unlock, and release GRU CBR/DSR resources with a handle returned by `gru_reserve_async_resources()`.

## Control Flow

Callers create a queue descriptor around preallocated memory, then senders call `gru_send_message_gpa()` with one- or two-cacheline payloads. Receivers poll `gru_get_next_message()` and must call `gru_free_message()` in order to advance the queue. Async users reserve resources for a blade, lock them to receive CB/DSR pointers, issue their own GRU instructions, optionally wait on completion, then unlock and eventually release the reservation.

## Dependencies

The header relies on Linux completion support via `struct completion` and GRU constants provided indirectly by implementation headers. Implementations live in `grukservices.c` and require GRU context/state support from the broader GRU driver.

## Integration Points

The SGI XP UV implementation includes this header to implement cross-partition remote memory copies and MMR reads through GRU services. Kernel drivers using async GRU instructions can bind completions to reserved resources, while queue users depend on the descriptor's interrupt vector and pnode/apic fields for cross-partition notification.

## Risks

The API assumes queue memory is contiguous physical memory and cacheline aligned; violating that contract can lead to hardware queue failures rather than clean software errors. Message payload users must avoid the first 32 bits because GRU queue transport owns that area. Async reservation currently has a limited one-reservation-per-blade model in the implementation, so callers must handle a zero handle.

## Test/Build Signals

Successful builds show that all exported prototypes match `grukservices.c`. Runtime validation comes from message queue send/receive quicktests, callers observing `MQE_OK` or retryable `MQE_CONGESTION`, and XP UV paths reporting `xpSuccess` from GRU-backed remote memory helpers.
