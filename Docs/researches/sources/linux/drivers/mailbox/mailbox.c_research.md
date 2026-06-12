# Research: sources/linux/drivers/mailbox/mailbox.c

## Purpose
`mailbox.c` is the common Linux mailbox framework implementation. It manages mailbox controller registration, client binding, message queueing, TX completion, polling timers, channel lookup from firmware properties, and exported client/controller APIs.

## Important APIs/data structures
Global state is `mbox_cons`, protected by `con_mutex`, containing registered `struct mbox_controller` instances. Each `struct mbox_chan` uses a spinlock, ring buffer fields, active request marker, client pointer, txdone method, and completion for blocking sends. Exported APIs include `mbox_send_message`, `mbox_flush`, `mbox_request_channel`, `mbox_request_channel_byname`, `mbox_bind_client`, `mbox_free_channel`, `mbox_chan_received_data`, `mbox_chan_txdone`, `mbox_client_txdone`, `mbox_client_peek_data`, `mbox_chan_tx_slots_available`, `mbox_controller_register`, `mbox_controller_unregister`, and `devm_mbox_controller_register`.

## Control flow
`mbox_send_message()` validates the channel, enqueues the message with `add_to_rbuf()`, and calls `msg_submit()`. `msg_submit()` finds the oldest queued entry, invokes optional client `tx_prepare`, calls the controller `send_data`, marks it active on success, and starts the poll hrtimer when needed. Completion flows through `mbox_chan_txdone()`, `mbox_client_txdone()`, or the polling hrtimer, all of which call `tx_tick()` to clear active state, submit the next message, notify `tx_done`, and complete blocking sends. Channel request parses `mboxes` firmware references, finds the matching controller, translates via `fw_xlate` or `of_xlate`, and binds the client.

## Dependencies
The framework depends on device properties/fwnode parsing, OF compatibility translation, module reference counting, hrtimers, mutexes, spinlocks, completions, and exported kernel symbols.

## Integration points
Controller drivers register `mbox_controller` objects and callbacks; client drivers request channels, send messages, receive callbacks, and free channels. Default firmware translation maps the first mailbox cell to a channel index.

## Risks
The framework assumes message pointers remain valid until txdone. Blocking sends with no timeout effectively wait in one-hour chunks. RX is unbuffered, so callbacks must keep up. Controller/client txdone capability mismatches are logged and ignored.

## Test/build signals
Signals include successful compile of exported APIs, controller registration/unregistration tests, firmware channel lookup behavior, queue-full `-ENOBUFS`, polling and IRQ txdone paths, blocking timeout behavior, and module reference release on channel free.
