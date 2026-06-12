# Research: sources/linux/net/rxrpc/local_event.c

## Purpose

`local_event.c` handles local-endpoint event packet support for RxRPC VERSION packets. It builds the local version string and sends VERSION replies to peers that request them.

## Important APIs and Data Structures

- `rxrpc_gen_version_string()` initializes the static `rxrpc_version_string` as `"linux-<UTS_RELEASE> AF_RXRPC"` truncated to fit 65 bytes.
- `rxrpc_send_version_request()` sends a VERSION packet reply to the source address of an incoming VERSION request.
- It uses `struct rxrpc_local`, `struct rxrpc_host_header`, `struct rxrpc_wire_header`, `struct rxrpc_skb_priv`, `struct sockaddr_rxrpc`, `struct msghdr`, and `struct kvec`.

## Control Flow

During initialization, `rxrpc_gen_version_string()` formats the version string using generated `UTS_RELEASE`. When `io_thread.c` receives a VERSION packet from a client-to-server direction with a zero byte payload, it calls `rxrpc_send_version_request()`. This function extracts the peer address from the skb, builds a wire header echoing epoch, cid, call number, and service ID, sets packet type VERSION, flips the client-initiated direction flag, attaches the static version string as payload, and sends the message through the local UDP socket with `kernel_sendmsg()`.

## Dependencies

The file depends on kernel UTS release generation, skb address extraction from `utils.c`, UDP socket send support, RxRPC protocol headers, local endpoint socket state, and tracepoints for transmit success/failure.

## Integration Points

`io_thread.c` validates and dispatches incoming VERSION packets to this file. AF_RXRPC initialization calls `rxrpc_gen_version_string()` through the prototype in `ar-internal.h`. The response uses the same local UDP socket and wire header format as other output paths, but remains local-event-specific and does not allocate a call or connection.

## Risks

The response direction flag must be inverted relative to the request; otherwise the peer can misclassify the packet. Address extraction failure must silently stop the reply. The static version string length is fixed and sent in full, so initialization must happen before replies and truncation must keep the string NUL-padded enough for protocol expectations. VERSION handling bypasses call/connection state, so it must not trust packet fields beyond what is needed for the reply.

## Test and Build Signals

Signals include a generated version string containing the running kernel release prefix, VERSION requests receiving VERSION replies, no connection or call allocation for VERSION traffic, tracepoints for VERSION transmit success/failure, and safe discard on unsupported source address extraction.
