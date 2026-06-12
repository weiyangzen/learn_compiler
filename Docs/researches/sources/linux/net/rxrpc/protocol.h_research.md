# Research: sources/linux/net/rxrpc/protocol.h

## Purpose
This header defines the on-wire RxRPC packet formats and protocol constants used by transmit, receive, ACK, jumbo, and security code. It is the authoritative local description of packet headers and security payload layouts for this subset.

## Important APIs and Data Structures
Important types include `rxrpc_seq_t`, `rxrpc_serial_t`, their network-order variants, `struct rxrpc_wire_header`, `struct rxrpc_jumbo_header`, `struct rxrpc_ackpacket`, `struct rxrpc_acktrailer`, `struct rxkad_challenge`, `struct rxkad_response`, `struct rxgk_header`, and `struct rxgk_response`. Constants define packet types, header flags, connection/channel id masks, ACK reasons, ACK element values, jumbo sizes, and `RXRPC_RANDOM_EPOCH`.

## Control Flow
The header has no executable control flow. Its definitions drive how output code serializes packets, input code parses packets, ACK code interprets selective ACK vectors, jumbo processing splits or combines subpackets, and security modules build/validate challenge, response, integrity, and encrypted payload metadata.

## Dependencies
It depends on Linux integer and endian types supplied by the including context. The structures are packed where required to match wire layout. Consumers must perform explicit host/network byte-order conversion.

## Integration Points
`output.c`, `recvmsg.c`, `rxkad.c`, `rxgk.c`, peer MTU code, and proc/stat reporting all rely on these constants and layouts. Public uAPI values in `linux/rxrpc.h` must remain semantically compatible with these packet-level definitions.

## Risks
Changing any packed structure or constant changes the wire protocol. The same flag value has context-sensitive meanings, such as jumbo DATA versus slow-start ACK support. `RXRPC_MAXCALLS` and channel masks shape connection id encoding and must match connection/channel code. Jumbo size calculations must remain below UDP/IP limits.

## Test and Build Signals
Build signals are broad: almost all AF_RXRPC objects include these definitions. Runtime validation comes from interoperating with existing RxRPC/AFS peers, correct packet decode in traces, ACK reason handling, jumbo packet acceptance, rxkad/rxgk handshakes, and no endian/layout mismatches on mixed architectures.
