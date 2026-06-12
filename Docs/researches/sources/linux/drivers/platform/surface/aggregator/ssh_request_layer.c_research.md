# Research: sources/linux/drivers/platform/surface/aggregator/ssh_request_layer.c

## Purpose

This file implements the SSH request transport layer above the packet layer. It maps higher-level SSAM requests to SSH packets, limits request concurrency, matches responses by request ID, dispatches events, handles request timeouts and cancellation, and provides flush/start/shutdown lifecycle operations.

## Important APIs/Data Structures

- Public APIs include `ssh_request_init()`, `ssh_rtl_init()`, `ssh_rtl_start()`, `ssh_rtl_submit()`, `ssh_rtl_cancel()`, `ssh_rtl_flush()`, `ssh_rtl_shutdown()`, and `ssh_rtl_destroy()`.
- `struct ssh_rtl` owns an embedded `struct ssh_ptl`, request queue, pending request list/count, TX work item, response timeout reaper, and event callback operations.
- `struct ssh_request` uses state bits for queued, pending, transmitting, transmitted, response received, canceled, completed, flush, and has-response behavior.
- `ssh_rtl_packet_ops` connects packet completion and release callbacks back to request completion and release.
- `SSH_RTL_MAX_PENDING`, `SSH_RTL_TX_BATCH`, and `SSH_RTL_REQUEST_TIMEOUT` constrain concurrency, workqueue fairness, and response wait time.

## Control Flow

- Request initialization configures the underlying packet as sequenced unless `SSAM_REQUEST_UNSEQUENCED` is set and rejects unsequenced requests that expect responses.
- Submission validates response/sequencing invariants, atomically binds the request packet to the embedded PTL, queues the request, and schedules TX work.
- TX work removes processable requests from the queue, marks them pending, and submits their packets to the packet layer. It processes a bounded batch to avoid workqueue monopolization.
- Packet completion marks the request transmitted. Requests without responses are completed immediately; requests with responses start the response timeout reaper.
- RX data from the packet layer is parsed as command payload. Host-targeted event request IDs are dispatched through `ops.handle_event`; non-event request IDs are matched against pending requests and completed with response data.
- Cancellation has distinct non-pending and pending paths to handle unsubmitted, queued, transmitting, and response-waiting requests.
- Flush queues a special unsequenced flush request/packet and waits for its release to prove earlier requests have completed.
- Shutdown marks the RTL down, claims queued requests, cancels TX work, shuts down the packet layer, cancels timeout work, and completes claimed requests with `-ESHUTDOWN`.

## Dependencies

- Uses Linux completions, delayed work, spinlocks, atomics, ktime, lists, unaligned access helpers, and optional error injection.
- Depends on `<linux/surface_aggregator/serial_hub.h>` and `<linux/surface_aggregator/controller.h>` for protocol structures, request flags, request IDs, and SSAM callback types.
- Depends on local `ssh_packet_layer.h` for packet submission/lifecycle and `trace.h` for request and response tracepoints.

## Integration Points

- Higher-level controller code submits `struct ssh_request` objects and receives completion callbacks via `struct ssh_request_ops`.
- Incoming packet data arrives through the PTL callback `ssh_rtl_rx_data()`.
- Event handling is delegated to `struct ssh_rtl_ops.handle_event`, allowing controller/event registry code to process SSAM events.
- The packet layer sees requests as normal packets and reports TX/ACK completion through `ssh_rtl_packet_callback()`.

## Risks

- Response matching assumes request IDs uniquely identify pending requests and generally arrive in order; unexpected responses are dropped.
- The layer relies on the invariant that response-bearing requests are sequenced so response and ACK handling are synchronized on the RX thread.
- Cancellation races with submission and packet completion are handled through careful barriers and state bits; changes to state transitions can reintroduce lost updates.
- Timeout completion removes pending requests but does not cancel already delivered responses; late responses become unexpected messages.
- `ssh_rtl_flush()` maps canceled flush completion to `-ETIMEDOUT`, so callers must distinguish timeout from ordinary cancellation context.

## Test/Build Signals

- Build signal: packet and request layers must compile together because the request layer embeds the PTL and uses packet callbacks.
- Runtime signals include `ssam_request_submit`, `ssam_request_complete`, `ssam_request_timeout`, `ssam_rx_response_received`, `ssam_rx_event_received`, and `ssam_rtl_timeout_reap` tracepoints.
- Behavioral tests should cover response requests, no-response requests, event dispatch, flush ordering, shutdown completion, response timeout, and cancellation before and after packet submission.
- Error-injection builds can drop responses to exercise timeout paths.
