# Research: sources/linux/net/tls/trace.h

## Purpose
This header declares TLS trace events, primarily for kTLS device offload setup and resynchronization. It defines the `tls` trace system and provides structured event payloads for socket pointer, TCP sequence numbers, record numbers, record lengths, direction, encryption/decryption status, and return codes.

## Important APIs/data structures
- `TRACE_EVENT(tls_device_offload_set)` records device offload setup result with direction, TCP sequence, record number, and return code.
- `TRACE_EVENT(tls_device_decrypted)` records RX device decryption status for a record.
- `TRACE_EVENT(tls_device_rx_resync_send)`, `tls_device_rx_resync_nh_schedule`, and `tls_device_rx_resync_nh_delay` observe RX resync behavior.
- `TRACE_EVENT(tls_device_tx_resync_req)` and `tls_device_tx_resync_send` observe TX resync requests and sends.
- `get_unaligned_be64(rec_no)` converts TLS record sequence bytes to a printable u64 in trace payloads.

## Control flow
- Each event macro defines prototype arguments, stored fields, fast assignment, and printk formatting.
- The include guard allows multi-read use required by tracepoint generation.
- The bottom `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` section lets `trace.c` instantiate the events.

## Dependencies
- Uses Linux tracepoint macros, `<linux/unaligned.h>`, and a forward declaration of `struct sock`.
- Consumers are TLS device/offload code paths that include this header and call generated `trace_tls_*()` helpers.

## Integration points
- `trace.c` includes this header with `CREATE_TRACE_POINTS` to instantiate events.
- Device offload code can use these events for debugging record setup, decrypted state, and resync behavior without adding ad hoc logging.

## Risks
- Trace payloads include raw `struct sock *` pointers, so visibility depends on kernel pointer formatting and tracing permissions.
- Event prototypes must stay synchronized with call sites; tracepoint signature changes are compile-time breaking.
- Record-number pointers must reference at least 8 bytes because the fast assignment reads a big-endian u64.

## Test/build signals
- Build should generate `trace_tls_device_offload_set`, `trace_tls_device_decrypted`, and resync trace helpers.
- Runtime tracing can be checked by enabling events in `/sys/kernel/tracing/events/tls/` while exercising TLS device offload and resync paths.
