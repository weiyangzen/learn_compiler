# Research: sources/linux/net/handshake/alert.c

## Purpose
Provides TLS alert send/receive helpers for kernel TLS sockets and exports record-type parsing for consumers.

## Important APIs/Data Structures
- `tls_alert_send()` sends a two-byte TLS alert with control message `TLS_SET_RECORD_TYPE`.
- `tls_get_record_type()` extracts `TLS_GET_RECORD_TYPE` from a control message.
- `tls_alert_recv()` reads alert level and description from an incoming message iterator.
- Tracepoints `trace_tls_alert_send`, `trace_tls_contenttype`, and `trace_tls_alert_recv` instrument activity.

## Control Flow
`tls_alert_send()` builds an alert payload, creates a `SOL_TLS` control message setting record type to alert, initializes a kvec iterator, and calls `sock_sendmsg()` with `MSG_DONTWAIT`. Receive helpers inspect cmsg metadata or read the first two bytes of the kvec payload and trace the result.

## Dependencies
- Kernel TLS headers `<net/tls.h>` and `<net/tls_prot.h>`.
- Socket and message APIs, including `sock_sendmsg()` and `iov_iter_kvec()`.
- Handshake trace events.

## Integration Points
- `tlshd.c` uses `tls_alert_send()` to send `close_notify` when a TLS handshake-established session is closed.
- `tls_get_record_type()` and `tls_alert_recv()` are exported for other kTLS consumers.

## Risks
- `tls_alert_recv()` assumes `msg->msg_iter.kvec` points to at least two bytes; callers must only use it on validated alert records.
- Nonblocking alert send can fail and returns the socket send errno.
- Control-message buffer layout must stay aligned with kTLS record-type API.

## Test/Build Signals
- Exported symbols must link against kTLS consumers.
- Tracepoints provide runtime visibility.
- No direct unit test is defined in this file.
