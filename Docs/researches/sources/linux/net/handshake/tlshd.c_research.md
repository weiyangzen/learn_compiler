# Research: sources/linux/net/handshake/tlshd.c

## Purpose
Adapts the generic handshake service to TLS handshakes performed by the `tlshd` user-space handler. It exports client/server TLS handshake request APIs for anonymous, X.509, and PSK modes.

## Important APIs/Data Structures
- `struct tls_handshake_req` is private request data carrying completion callback, message type, timeout, auth mode, peer name, keyring/certificate/key ids, and peer identities.
- `tls_handshake_proto` registers handler class `HANDSHAKE_HANDLER_CLASS_TLSHD`, private size, notification flag, accept callback, and done callback.
- Exported APIs: `tls_client_hello_anon()`, `tls_client_hello_x509()`, `tls_client_hello_psk()`, `tls_server_hello_x509()`, `tls_server_hello_psk()`, `tls_handshake_cancel()`, and `tls_handshake_close()`.

## Control Flow
Public API functions allocate a generic handshake request, initialize TLS-private fields, set message type and auth mode, populate credentials or peer ids, then submit the request. `tls_handshake_accept()` optionally links a private keyring into the process keyring, builds a generic-netlink response with socket fd, message type, peer name, timeout, keyring, auth mode, and auth-specific peer identity or certificate attributes. `tls_handshake_done()` records remote peer ids from repeated DONE attributes, marks session state on success, and invokes the consumer callback with negative status conversion and primary peer id. `tls_handshake_close()` sends a TLS warning close-notify once for established sessions.

## Dependencies
- Generic handshake request API from `request.c` and netlink helper `handshake_genl_put()`.
- Key management APIs when `CONFIG_KEYS` is enabled.
- TLS protocol constants and alert helper `tls_alert_send()`.
- UAPI handshake attributes and auth/message constants.

## Integration Points
- Kernel TLS consumers call exported functions to request user-space TLS setup on a socket.
- User-space `tlshd` receives ACCEPT replies and sends DONE commands through the generic handshake family.
- Close notification integrates with the alert helper in `alert.c`.

## Risks
- `tls_client_hello_psk()` references `ARRAY_SIZE(treq->th_peerid)` before `treq` is assigned; the expression is compile-time but the pattern is easy to misread and fragile.
- Peer id array is capped at five entries; excess remote auth attrs are silently truncated by `min_t()`.
- Keyring linking affects process credentials and can fail before a response is sent.

## Test/Build Signals
- Built into `handshake.o`.
- Generic request lifecycle is covered by KUnit, but TLS-specific netlink payload construction is not directly tested in the listed files.
