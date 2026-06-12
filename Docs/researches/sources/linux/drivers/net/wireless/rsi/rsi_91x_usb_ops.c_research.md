# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_usb_ops.c

## Purpose
`rsi_91x_usb_ops.c` contains the USB RX worker for the RSI 91x transport. It is intentionally small: URB completion in `rsi_91x_usb.c` queues received SKBs, and this thread drains that queue into the common packet parser.

## Important APIs/data structures
- `rsi_usb_rx_thread(struct rsi_common *common)` is the only function in this file.
- It uses `struct rsi_hw` and `struct rsi_91x_usbdev` to find the USB RX queue and RX thread control block.
- It consumes `dev->rx_q`, waits on `dev->rx_thread.event`, checks `dev->rx_thread.thread_done`, calls `rsi_read_pkt()`, and exits with `kthread_complete_and_exit()`.

## Control flow
The USB transport initializes `dev->rx_q`, initializes `dev->rx_thread.event`, and creates this thread from `rsi_usb_init_rx()`. URB completion handlers enqueue SKBs onto `dev->rx_q` and set the RX event. The thread wakes, resets the event, and repeatedly dequeues all available SKBs. Each SKB is passed to `rsi_read_pkt(common, skb->data, 0)`, with `0` telling the common parser that packet length comes from USB frame descriptors rather than a transport-provided aggregate length. The SKB is freed after parsing.

If `rsi_read_pkt()` returns an error, the thread logs the failure and continues draining subsequent packets. When disconnect sets `thread_done` and wakes the event, the loop exits. The thread logs termination, purges any remaining queued RX SKBs, completes its completion object, and exits through the kthread helper.

## Dependencies
- USB private structure and queue definitions from `rsi_usb.h`.
- Common event/thread helpers and `rsi_read_pkt()` from `rsi_common.h` and `rsi_91x_main.c`.
- Linux SKB queue APIs and kthread completion helpers.

## Integration points
- Created and killed by `rsi_91x_usb.c`, not by common code directly.
- Receives SKBs only from USB URB completion; it does not submit URBs or interact with USB core itself.
- Converts the USB transport-specific RX queue into the shared RSI RX parser, which then dispatches Wi-Fi management/data and coex/BT frames.

## Risks
- If the URB completion path fails to set the event after enqueueing, packets remain queued until another event or shutdown.
- `rsi_read_pkt()` errors are logged but do not trigger transport reset; repeated malformed USB frames can cause continuous drops.
- The thread frees SKBs after parsing, so `rsi_read_pkt()` must not retain pointers into the original USB SKB buffer.
- Shutdown depends on setting `thread_done` and waking the event; otherwise disconnect can block waiting for thread completion.

## Test/build signals
- Build signal: the file must link with `rsi_read_pkt()` and USB private structures from `rsi_usb.h`.
- Runtime success signals: RX event wakes the thread, queued SKBs are drained, valid frames are dispatched by `rsi_read_pkt()`, and the queue is purged on shutdown.
- Failure signals: growing `rx_q`, repeated "Failed To read data" logs, or kthread completion not reached during USB disconnect.
