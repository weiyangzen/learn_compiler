# Research: sources/linux/drivers/net/wireless/ti/wl1251/tx.c

## Purpose
`tx.c` implements wl1251 transmit queuing from mac80211 SKBs into firmware double buffers and handles firmware TX completion results back to mac80211.

## Important APIs/Data Structures
Public APIs are `wl1251_tx_work()`, `wl1251_tx_complete()`, and `wl1251_tx_flush()`. Core structures are `struct tx_double_buffer_desc`, `struct tx_result`, `wl->tx_queue`, `wl->tx_frames[]`, `wl->data_in_count`, and `wl->next_tx_complete`.

## Control Flow
`wl1251_tx_work()` drains `wl->tx_queue` under the mutex, wakes ELP once, sends frames until the firmware double buffer is busy or an error occurs, then schedules ELP sleep. `wl1251_tx_frame()` handles key default changes, monitor-mode injection join, path status, header fill, packet copy, and firmware trigger. Completion reads the cyclic result ring, processes done entries, returns SKBs via `ieee80211_tx_status_skb()`, clears firmware-owned result entries, wakes queues if watermarks allow, and advances the ring index.

## Dependencies
It depends on `tx.h` descriptors/status bits, `io.h` memory/register access, `ps.h` ELP helpers, `event.h` join wait for injection, and mac80211 SKB/TX status APIs.

## Integration Points
`main.c` enqueues SKBs in `wl1251_op_tx()` and invokes completion from IRQ work. `init.c` populates data-path addresses required for ring access. Key setup in `main.c` influences hardware encryption handling here.

## Risks
SKB ownership is subtle: frames in `wl->tx_frames` must be cleared exactly once. TKIP IV headroom and 4-byte alignment rewrites can corrupt frames if descriptors are miscomputed. `wl1251_tx_flush()` skips freeing some status-not-requested SKBs, which should be reviewed if behavior changes.

## Test/Build Signals
Runtime signs include TX traffic, ACK status propagation, queue stop/wake at watermarks, no invalid packet ID errors, and successful injection behavior in monitor mode.
