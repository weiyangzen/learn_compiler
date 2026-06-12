# Research: sources/linux/include/net/handshake.h

## Purpose
Declares the kernel TLS handshake service interface used to request user-assisted client or server TLS handshakes over sockets.

## Important APIs/Data Structures
`tls_done_func_t` is the completion callback reporting status and peer identity. `struct tls_handshake_args` carries socket, completion callback, user data, peer name, timeout, keyring/certificate/private-key serials, and accepted peer IDs. APIs initiate anonymous, X.509, or PSK client/server hellos, cancel or close handshakes, and inspect TLS record/alert control messages.

## Control Flow
Callers populate `tls_handshake_args`, submit a specific client/server handshake request with allocation flags, and receive asynchronous completion through `ta_done`. Cancellation and close helpers handle socket teardown or abort. Record and alert helpers parse ancillary message details for TLS control flow.

## Dependencies
Uses sockets, sock pointers, key serial types, cmsghdr/msghdr concepts, and GFP allocation flags via declarations in included or including contexts.

## Integration Points
Used by kernel consumers that need TLS session establishment without embedding a TLS handshake implementation. It integrates sockets, keyrings, certificates, PSK/X.509 policy, and Generic Netlink handshake service internals.

## Risks
Completion is asynchronous, so caller-owned `ta_data` and socket lifetime must outlive the request or be canceled safely. Sentinel constants use zero to mean omitted key material. The peer ID array is fixed at five entries.

## Test/Build Signals
Signals include handshake request submission for anonymous/X.509/PSK modes, timeout and cancel behavior, socket close cleanup, callback status delivery, and TLS alert parsing.
