# Research: sources/linux/drivers/net/ipa/gsi_private.h

## Purpose

This private header defines the interface shared only between `gsi.c` and `gsi_trans.c`. It separates transaction internals and ring helper calls from the broader public GSI API while documenting that no other modules should include it.

## Important APIs/Data Structures

- `GSI_RING_ELEMENT_SIZE` fixes channel TRE and event elements at 16 bytes.
- Transaction state helpers include `gsi_trans_move_complete()`, `gsi_trans_move_polled()`, `gsi_trans_complete()`, `gsi_channel_trans_mapped()`, `gsi_channel_trans_complete()`, and `gsi_channel_trans_cancel_pending()`.
- Transaction lifecycle helpers include `gsi_channel_trans_init()` and `gsi_channel_trans_exit()`.
- Hardware/ring helpers include `gsi_channel_doorbell()`, `gsi_channel_update()`, and `gsi_ring_virt()`.
- TX accounting callbacks from transaction commit flow into GSI/IPA endpoint code through `gsi_trans_tx_committed()` and `gsi_trans_tx_queued()`.

## Control Flow

The header itself has no executable flow. Its declarations support the transaction path where `gsi_trans.c` fills TREs, maps them to transactions, and rings doorbells through `gsi.c`; and the completion path where `gsi.c` receives events, updates transaction state, and asks `gsi_trans.c` to finish and free transactions.

## Dependencies

It includes Linux integer types and forward-declares GSI runtime structures. It depends on both implementation files agreeing on ring element size, transaction state order, and ownership of channel update/doorbell behavior.

## Integration Points

`gsi_trans.c` includes this header to reach ring and doorbell helpers implemented in `gsi.c`. `gsi.c` includes it to call transaction state and completion helpers implemented in `gsi_trans.c`. The boundary is internal to the GSI subsystem and intentionally not exported to IPA endpoint, command, or platform-data code.

## Risks

Including this header outside `gsi.c` or `gsi_trans.c` would spread internal invariants. The 16-byte ring element size is enforced by build checks in both implementation paths; changing it requires hardware-aware updates. Transaction state movement functions assume ordered completion and modulo transaction indices, so misuse can corrupt allocation/completion queues.

## Test/Build Signals

Build signals are successful compilation of `gsi.c` and `gsi_trans.c` plus their `BUILD_BUG_ON()` checks for ring element sizes. Runtime signals are correct doorbell advancement, event-to-transaction mapping, cancelled transaction completion after reset, and TX accounting callbacks firing in order.
