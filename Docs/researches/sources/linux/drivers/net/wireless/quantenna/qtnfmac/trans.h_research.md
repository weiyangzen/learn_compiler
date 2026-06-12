# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/trans.h

## Purpose
`trans.h` declares the qtnfmac QLINK transport state and public control-transport functions used by bus, command, and event code.

## Important APIs/data structures
- Command constants: `QTNF_CMD_FLAG_RESP_REQ`, `QTNF_MAX_CMD_BUF_SIZE`, and `QTNF_DEF_CMD_HROOM`.
- Forward declaration `struct qtnf_bus`.
- `struct qtnf_cmd_ctl_node` stores the current command completion, response SKB, sequence number, wait flag, and spinlock.
- `struct qtnf_qlink_transport` stores the current command node plus asynchronous event queue and queue limit.
- Public APIs: `qtnf_trans_init()`, `qtnf_trans_free()`, `qtnf_trans_send_next_cmd()`, `qtnf_trans_handle_rx_ctl_packet()`, and `qtnf_trans_send_cmd_with_resp()`.

## Control flow
This header only declares state and functions. The state shape implies one in-flight synchronous command protected by `resp_lock`, with asynchronous events accumulated in `event_queue` for deferred processing.

## Dependencies
The header includes kernel module, SKB, mutex/kernel headers, and `qlink.h`. It depends on completions and spinlocks being available through included kernel context and on `struct qtnf_bus` being defined by bus/core code.

## Integration points
- `struct qtnf_bus` embeds `struct qtnf_qlink_transport`.
- Bus RX paths call `qtnf_trans_handle_rx_ctl_packet()`.
- Command paths call `qtnf_trans_send_cmd_with_resp()` and consume the returned response SKB.
- Event work drains `event_queue`.

## Risks
- `qtnf_trans_send_next_cmd()` is declared here but not implemented in the assigned `trans.c`, so users should verify whether it is implemented elsewhere or is stale API.
- The current-command state supports a single outstanding response; parallel command users can race without higher-level locking.
- Queue length limits must be initialized before events arrive.

## Test/build signals
- Compile/link checks should catch missing users or stale declarations if the symbol is referenced.
- Runtime signals should verify transport init occurs before bus RX and that free drains queued event SKBs.
- Concurrency tests should ensure command senders are serialized above this layer.
