# Research: sources/linux/include/linux/mailbox_client.h

## Purpose
Declares the generic mailbox client API used by kernel drivers that send or receive messages through mailbox controllers. It defines client callbacks, channel acquisition, message submission, flush, TX-done notification, data peek, and channel release.

## Important APIs/Data Structures
- `struct mbox_client` stores the client device, blocking TX policy, timeout, software TX-done capability, and callback hooks.
- `mbox_request_channel()` and `mbox_request_channel_byname()` acquire channels from firmware descriptions.
- `mbox_bind_client()` attaches an existing channel to a client.
- `mbox_send_message()`, `mbox_flush()`, `mbox_client_txdone()`, `mbox_client_peek_data()`, `mbox_chan_tx_slots_available()`, and `mbox_free_channel()` are the main runtime operations.

## Control Flow
A driver initializes `struct mbox_client`, requests a channel, optionally prepares each payload through `tx_prepare`, calls `mbox_send_message()`, and receives completion through `tx_done` or explicit blocking behavior. RX data is delivered via `rx_callback`. Clients that receive protocol-level acknowledgements call `mbox_client_txdone()`.

## Dependencies
Includes `linux/device.h` and `linux/of.h`; relies on `struct mbox_chan` from the mailbox core/controller side.

## Integration Points
Used by SoC firmware, remoteproc, power-management, and IPC clients that want a transport-neutral mailbox API. It pairs with `mailbox_controller.h`, whose controller drivers implement the actual channel operations.

## Risks
Callbacks are documented as atomic, so sleeping or heavy work in callbacks is unsafe. `knows_txdone` must match the controller TX-done method or queued messages can stall or complete twice. Blocking timeouts are in milliseconds and must be chosen to avoid long stalls in callers.

## Test/Build Signals
Build coverage is broad through any `CONFIG_MAILBOX` client. Runtime tests should exercise named/indexed channel lookup, atomic callback paths, blocking and nonblocking send modes, queue slot exhaustion, flush timeout, and client-driven TX-done.
