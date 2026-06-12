# Research: sources/linux/drivers/infiniband/hw/hfi1/pinning.h

## Purpose

This header exposes the HFI1 system-memory pinning interface used by user SDMA code. It intentionally keeps the implementation private while declaring the queue lifecycle hooks and packet page-append operation implemented in `pin_system.c`.

## Important APIs/Data Structures

- Forward declarations cover `struct hfi1_user_sdma_pkt_q`, `struct user_sdma_request`, `struct user_sdma_txreq`, and `struct user_sdma_iovec`.
- `hfi1_init_system_pinning()` initializes the MMU-aware pinning handler for a user SDMA packet queue.
- `hfi1_free_system_pinning()` tears that handler down.
- `hfi1_add_pages_to_sdma_packet()` pins or reuses pages for an iovec and adds them to an SDMA tx request while updating packet accounting.

## Control Flow

- User SDMA queue setup includes `hfi1_init_system_pinning()` once the packet queue exists.
- Packet construction calls `hfi1_add_pages_to_sdma_packet()` with the current request, tx request, iovec cursor, and data budget.
- Queue teardown calls `hfi1_free_system_pinning()` to release cached pinned mappings and unregister MMU notification state.

## Dependencies

- Requires `u32` from kernel integer types via includers.
- The concrete structures are defined in HFI1 user SDMA and pinning implementation files, not in this header.
- Depends on the HFI1 MMU RB implementation indirectly through the functions it declares.

## Integration Points

- Included by `pin_system.c` for implementation consistency and by user SDMA code that needs pinning lifecycle and packet-building operations.
- The API boundary lets user SDMA code remain agnostic about the MMU RB cache and page-vector details.

## Risks

- Because the header uses forward declarations, callers can compile without knowing ownership details; incorrect assumptions about iovec advancement or page lifetime must be learned from the implementation contract.
- `hfi1_add_pages_to_sdma_packet()` mutates request/iovec state through pointers, so callers must pass the active iovec cursor and data-remaining value, not copies they intend to keep unchanged.
- The header does not expose a capability check; callers are expected to initialize pinning before using the packet append API.

## Test/Build Signals

- Build signal: any mismatch between this header and `pin_system.c` prototypes breaks compilation for user SDMA call sites.
- Integration signal: user SDMA queue initialization and teardown should link against `hfi1_init_system_pinning()` and `hfi1_free_system_pinning()`.
- Packet signal: sends using system-memory iovecs should call `hfi1_add_pages_to_sdma_packet()` and correctly observe reduced packet data remaining.
