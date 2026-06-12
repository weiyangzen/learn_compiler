# Research: sources/linux/drivers/platform/surface/aggregator/ssh_packet_layer.h

## Purpose

This header declares the Surface Aggregator SSH packet transport layer interface and its main runtime state. It defines how upper layers submit packets, how lower serial code feeds received bytes and wakes transmission, and how the packet layer is initialized, started, shut down, and destroyed.

## Important APIs/Data Structures

- `enum ssh_ptl_state_flags` currently defines `SSH_PTL_SF_SHUTDOWN_BIT`, which blocks new packets and RX data once shutdown begins.
- `struct ssh_ptl_ops` exposes `data_received`, the callback used by the packet layer to deliver validated data-frame payloads upward.
- `struct ssh_ptl` embeds the serdev pointer, queue lock/list, pending lock/list/count, TX thread completions and waitqueue, RX thread/FIFO/parser buffer/duplicate sequence ring, retransmission timeout worker, and callbacks.
- Public functions cover lifecycle (`ssh_ptl_init()`, `ssh_ptl_destroy()`, `ssh_ptl_shutdown()`), threads (`ssh_ptl_tx_start()`, `ssh_ptl_tx_stop()`, `ssh_ptl_rx_start()`, `ssh_ptl_rx_stop()`), packet I/O (`ssh_ptl_submit()`, `ssh_ptl_cancel()`, `ssh_ptl_rx_rcvbuf()`), packet initialization, and control packet cache setup.
- Logging helpers `ptl_dbg()`, `ptl_info()`, `ptl_warn()`, and `ptl_err()` bind diagnostics to the underlying serdev device.

## Control Flow

- A user initializes `struct ssh_ptl` with a serdev and callbacks, starts TX/RX separately, submits initialized `struct ssh_packet` objects, and later flushes/shuts down through the owning upper layer.
- Lower-level serial receive callbacks call `ssh_ptl_rx_rcvbuf()` to enqueue bytes for the RX thread.
- Lower-level serial write wakeups call `ssh_ptl_tx_wakeup_transfer()` to release the TX thread from write-space waits unless shutdown has started.
- `ssh_ptl_get_device()` provides a safe device pointer for diagnostics and integration code.

## Dependencies

- Includes Linux atomic, kfifo, ktime, list, serdev, spinlock, waitqueue, and workqueue APIs.
- Includes `<linux/surface_aggregator/serial_hub.h>` for SSH packet/protocol definitions and local `ssh_parser.h` for the parser buffer type.
- Depends on `struct ssh_packet`, `struct ssh_packet_ops`, and `struct ssam_span` declarations from the Surface Aggregator protocol headers.

## Integration Points

- `struct ssh_rtl` embeds `struct ssh_ptl`, making this header the boundary between the packet layer and request layer.
- Serial hub code owns the serdev and is expected to connect its receive/write callbacks to the PTL public APIs.
- Control packet cache functions are module-level setup/teardown hooks used by the broader aggregator stack before ACK/NAK control traffic is allocated.

## Risks

- `struct ssh_ptl` exposes internal locks and lists to C files that include this header; misuse outside the packet layer could violate state invariants.
- `ssh_ptl_tx_wakeup_transfer()` ignores wakeups after shutdown, so callers must not rely on it for forced thread teardown.
- `ssh_ptl_get_device()` can return `NULL` if the serdev pointer is absent; callers must handle that case.
- Initialization and thread start are separate steps, so users must observe the expected lifecycle order.

## Test/Build Signals

- Build signal: any change to this header should compile both packet and request layers because `ssh_request_layer.h` embeds `struct ssh_ptl`.
- Runtime signal: successful serial hub startup should initialize the PTL, start both threads, accept packets, and route validated data to `data_received`.
- Shutdown signal: after `ssh_ptl_shutdown()`, new submissions and RX byte pushes should return `-ESHUTDOWN` or be ignored as documented.
