# Research: sources/linux/drivers/platform/surface/aggregator/ssh_request_layer.h

## Purpose

This header declares the SSH request transport layer built on top of the packet transport layer. It defines request-layer state, callbacks, lifecycle functions, submit/cancel operations, and helper accessors used by controller code.

## Important APIs/Data Structures

- `enum ssh_rtl_state_flags` defines `SSH_RTL_SF_SHUTDOWN_BIT` to reject new requests after shutdown starts.
- `struct ssh_rtl_ops` exposes `handle_event`, the callback for parsed SSH events.
- `struct ssh_rtl` embeds `struct ssh_ptl` and adds request queue/pending state, TX work, response timeout work, and request-layer callbacks.
- `ssh_rtl_get_device()` returns the underlying PTL device.
- `ssh_request_rtl()` maps a request back to its containing request layer by reading the packet's PTL pointer and using `container_of`.
- Public operations cover request init, RTL init/start/flush/shutdown/destroy, submit, and cancel.

## Control Flow

- An owning controller initializes `struct ssh_rtl`, starts it, then submits initialized `struct ssh_request` instances.
- Submitted requests are transformed into packet-layer submissions by the C implementation; responses and events flow back through packet-layer data callbacks.
- `ssh_rtl_flush()` provides a synchronization point for all previously submitted requests and the underlying packet layer.
- Shutdown is explicit and precedes destroy.

## Dependencies

- Includes Linux atomic, ktime, list, spinlock, and workqueue APIs.
- Includes Surface Aggregator serial hub and controller headers for protocol and request definitions.
- Includes `ssh_packet_layer.h` because `struct ssh_rtl` embeds the PTL and request helpers inspect packet ownership.

## Integration Points

- Controller code uses this header to manage the SSH request transport and hook event delivery.
- Request objects expose packet-layer state through the embedded packet and are completed through `struct ssh_request_ops`.
- Device logging macros reuse packet-layer logging so all request logs are tied to the serdev-backed device.

## Risks

- `ssh_request_rtl()` returns `NULL` for unsubmitted requests; callers must use the conditional logging helpers or otherwise check for NULL.
- Because `struct ssh_rtl` embeds the PTL, object lifetime must guarantee the RTL outlives all requests referencing that PTL.
- Flush, shutdown, and cancellation semantics depend on the C file's state machine; external users should not manipulate internal lists or state bits directly.

## Test/Build Signals

- Build signal: changing `struct ssh_rtl` affects all users that allocate it, especially controller initialization code.
- Runtime signal: `ssh_rtl_start()` should start both packet-layer TX/RX paths and scheduled request TX work without leaving queued requests stuck.
- API sanity checks include rejection of invalid request flags, `-ESHUTDOWN` after shutdown, and clean flush behavior under idle and busy queues.
