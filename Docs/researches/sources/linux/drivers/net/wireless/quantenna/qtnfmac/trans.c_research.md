# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/trans.c

## Purpose
`trans.c` implements the qtnfmac QLINK control transport layer above the bus. It serializes synchronous command/response matching, queues asynchronous firmware events, validates inbound control packet framing, and initializes/frees transport state.

## Important APIs/data structures
- `qtnf_trans_send_cmd_with_resp()` assigns a command sequence number, sends the SKB through `qtnf_bus_control_tx()`, waits for a matching response, and returns the response SKB to the caller.
- `qtnf_trans_handle_rx_ctl_packet()` validates inbound QLINK message length/type and dispatches command responses or events.
- `qtnf_trans_init()` initializes completion, response lock, current command state, and event queue.
- `qtnf_trans_free()` drains queued events.
- Static helpers `qtnf_trans_signal_cmdresp()` and `qtnf_trans_event_enqueue()` handle response matching and bounded event queueing.

## Control flow
A synchronous command path locks `curr_cmd`, increments `seq_num`, writes it into `struct qlink_cmd`, marks `waiting_for_resp`, sends the packet, and waits up to `QTNF_DEF_SYNC_CMD_TIMEOUT`. Inbound responses are routed by `qtnf_trans_handle_rx_ctl_packet()` to `qtnf_trans_signal_cmdresp()`, which checks that a response is expected and that the sequence number matches before storing the response SKB and completing the waiter. Inbound events are length-checked, appended to `event_queue` if below `event_queue_max_len`, and schedule `bus->event_work`.

## Dependencies
The file includes kernel types/export/slab headers and qtnfmac `core.h`, `commands.h`, `event.h`, and `bus.h`. It depends on SKBs, spinlocks, completions, workqueues, QLINK headers, and bus callbacks such as `qtnf_bus_control_tx()`.

## Integration points
- Command builders call `qtnf_trans_send_cmd_with_resp()` for firmware operations requiring replies.
- Bus RX paths call `qtnf_trans_handle_rx_ctl_packet()` when a control packet arrives.
- Event work in the bus/core layer consumes `bus->trans.event_queue`.
- `EXPORT_SYMBOL_GPL(qtnf_trans_handle_rx_ctl_packet)` exposes RX packet handling to bus modules.

## Risks
- Only one current synchronous command is tracked; concurrent command senders require external serialization.
- A response with a wrong sequence number is dropped, leaving the waiter to time out.
- `qtnf_trans_handle_rx_ctl_packet()` returns `-1` for successfully handled command responses because `ret` is initialized to `-1` and not reset in that branch; callers must not treat that as a fatal ownership signal after the SKB is consumed.
- Event queue overflow drops firmware events and can desynchronize cfg80211-visible state.

## Test/build signals
- Build verifies QLINK struct use and exported symbol linkage.
- Runtime signals include no `response timeout`, `unexpected response`, `seq num mismatch`, `event dropped`, or length mismatch warnings.
- Tests should cover malformed short packets, mismatched `header->len`, command response matching, event queue saturation, and interrupted command waits.
