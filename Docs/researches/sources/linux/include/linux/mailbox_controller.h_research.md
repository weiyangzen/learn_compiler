# Research: sources/linux/include/linux/mailbox_controller.h

## Purpose
Defines the provider side of the generic mailbox framework. Controller drivers use this header to register channels, implement send/startup/shutdown/flush/poll operations, and notify the core of received data or completed transmissions.

## Important APIs/Data Structures
- `MBOX_NO_MSG` distinguishes no active request from a valid `NULL` message payload.
- `MBOX_TXDONE_BY_IRQ`, `MBOX_TXDONE_BY_POLL`, and `MBOX_TXDONE_BY_ACK` identify completion mechanisms.
- `struct mbox_chan_ops` defines controller callbacks: `send_data`, `flush`, `startup`, `shutdown`, `last_tx_done`, and `peek_data`.
- `struct mbox_controller` stores the provider device, operations, channels, TX-done policy, firmware translation hooks, and poll timer internals.
- `struct mbox_chan` tracks owner client, queued messages, active request, completion object, lock, and controller-private data.
- Registration and event APIs include `mbox_controller_register()`, `devm_mbox_controller_register()`, `mbox_controller_unregister()`, `mbox_chan_received_data()`, and `mbox_chan_txdone()`.

## Control Flow
Controller drivers allocate channel arrays, fill `mbox_controller`, and register it. When a client sends, the mailbox core queues the payload and calls `send_data()` in atomic context. Completion is reported by IRQ, polling `last_tx_done()`, or client ACK. Inbound hardware data is pushed upward through `mbox_chan_received_data()`.

## Dependencies
Includes bits, completions, devices, hrtimers, OF, and types. It depends on spinlocks, lists, firmware node arguments, and the client-side `struct mbox_client` relationship.

## Integration Points
This header is the central handshake between mailbox hardware drivers and transport-neutral clients. Firmware translation hooks allow DT or generic fwnode mailbox specifiers to select channels.

## Risks
`send_data()` must not sleep, while `startup()` and `shutdown()` may sleep; mixing those contexts can break atomic callers. Controllers must not enable both IRQ and polling TX-done methods. The fixed `MBOX_TX_QUEUE_LEN` can become a bottleneck for high-throughput clients. Incorrect `active_req` handling can confuse `NULL` payloads without `MBOX_NO_MSG`.

## Test/Build Signals
Build signals include controller drivers registering with the mailbox core. Runtime validation should cover channel request/release, RX callback delivery, all TX-done modes, queue wraparound, poll timer behavior, fwnode/OF translation, and devm unregister cleanup.
