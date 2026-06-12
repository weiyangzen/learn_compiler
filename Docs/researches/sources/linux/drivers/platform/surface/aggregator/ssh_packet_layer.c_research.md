# Research: sources/linux/drivers/platform/surface/aggregator/ssh_packet_layer.c

## Purpose

This file implements the SSH packet transport layer used by the Surface Aggregator serial hub stack. It owns packet submission, priority queueing, serial transmission, receive-side frame parsing, ACK/NAK handling, duplicate receive suppression, retransmission, timeout reaping, cancellation, shutdown, and packet reference lifetime.

## Important APIs/Data Structures

- Public entry points include `ssh_ptl_init()`, `ssh_ptl_destroy()`, `ssh_ptl_tx_start()`, `ssh_ptl_tx_stop()`, `ssh_ptl_rx_start()`, `ssh_ptl_rx_stop()`, `ssh_ptl_submit()`, `ssh_ptl_cancel()`, `ssh_ptl_rx_rcvbuf()`, `ssh_ptl_shutdown()`, `ssh_packet_init()`, `ssh_packet_get()`, and `ssh_packet_put()`.
- `struct ssh_ptl` contains the underlying `serdev_device`, packet queue, pending packet list, TX/RX threads, RX FIFO/parser buffer, recent sequence filter, retransmission timeout worker, and `ssh_ptl_ops`.
- `struct ssh_packet` instances are managed with `kref` ownership across queue, pending list, transmitter, receiver, and timeout paths. State bits such as locked, queued, pending, transmitting, transmitted, ACKed, canceled, and completed drive concurrency decisions.
- Control ACK/NAK packets are allocated from the `ssam_ctrl_packet` kmem cache and use `ssh_ptl_ctrl_packet_ops`.
- `SSH_PTL_MAX_PACKET_TRIES`, `SSH_PTL_MAX_PENDING`, `SSH_PTL_PACKET_TIMEOUT`, and RX buffer/FIFO sizes define the transport behavior limits.

## Control Flow

- Initialization stores the serial device, initializes locks/lists/completions/waitqueues, allocates the RX FIFO and parser buffer, configures retransmission timeout work, and clears the duplicate sequence ring.
- Submitting a packet validates packet type/data invariants, binds the packet to the PTL, inserts it by priority, and wakes the TX thread when capacity allows.
- The TX thread repeatedly pops a processable packet, marks it transmitting, moves sequenced packets into the pending set, writes data through `serdev_device_write_buf()`, and completes non-sequenced packets immediately after successful transmission.
- ACK reception removes the matching sequence from the pending list, waits until TX state is visible, locks and completes the packet, and wakes queued blocking traffic when pending capacity is available.
- NAK reception requeues all eligible pending packets. Timeout work similarly requeues expired packets until the try limit is reached, then completes them with `-ETIMEDOUT`.
- RX data is pushed by `ssh_ptl_rx_rcvbuf()` into a FIFO. The RX thread drains it into `sshp_buf`, repeatedly calls the parser, sends NAK on invalid framing, sends ACK for sequenced data frames, suppresses repeated sequenced data, and forwards payloads through `ops.data_received`.
- Shutdown sets the PTL shutdown bit, stops RX/TX threads, cancels timeout work, claims queued and pending packets, completes them with `-ESHUTDOWN`, and drops transport references.

## Dependencies

- Uses Linux kthreads, kfifo, completions, wait queues, spinlocks, delayed work, kref, kmem caches, `serdev`, unaligned access helpers, and optional kernel error injection.
- Uses SSH protocol structures, flags, offsets, CRC helpers, and packet helpers from `<linux/surface_aggregator/serial_hub.h>`.
- Uses local `ssh_msgb.h` for constructing ACK/NAK messages, `ssh_parser.h` for frame parsing, and `trace.h` for transport tracepoints.

## Integration Points

- The request layer sits above this file through `ssh_ptl_ops.data_received`, `ssh_ptl_submit()`, and packet completion callbacks.
- The serial hub/controller layer below must pass incoming bytes to `ssh_ptl_rx_rcvbuf()` and notify write availability through `ssh_ptl_tx_wakeup_transfer()`.
- Tracepoints expose packet submission, retransmission, timeout, cancellation, completion, RX frames, control packet allocation, and error-injection events.
- `CONFIG_SURFACE_AGGREGATOR_ERROR_INJECTION` provides hooks for dropped ACK/NAK/data packets, failed writes, and corrupted RX/TX data.

## Risks

- Correctness depends on packet state bits staying coherent with queue and pending membership under the documented lock order: pending lock before queue lock when both are needed.
- Completion does not imply all references are gone; release happens only when the final `kref` is dropped. Callers must not conflate completion and lifetime.
- Duplicate suppression applies only to sequenced data frames because unsequenced events can reuse sequence zero on some devices.
- Shutdown has a subtle queue/pending claiming path; overlapping membership is expected and guarded by the completed bit.
- Control packets are silently dropped if allocation fails, which can affect recovery from invalid RX data or sequenced data ACKing.

## Test/Build Signals

- Build coverage requires `CONFIG_SURFACE_AGGREGATOR` and the surrounding serial hub types to compile with tracepoints enabled.
- Runtime signals include trace events `ssam_packet_*`, `ssam_rx_frame_received`, `ssam_ptl_timeout_reap`, and control packet alloc/free events.
- Error-injection builds can exercise retransmit, NAK, CRC error, write failure, and timeout paths.
- Functional sanity is visible through successful ACK completion of sequenced packets, bounded retransmit attempts, no stuck pending count, and clean shutdown without packet leaks or hung kthreads.
