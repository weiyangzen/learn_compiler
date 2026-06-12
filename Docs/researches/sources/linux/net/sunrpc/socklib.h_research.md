# Research: sources/linux/net/sunrpc/socklib.h

## Purpose
`socklib.h` is the internal header for socket helper routines implemented in `socklib.c`. It exposes only the common receive-copy/checksum helper and the common XDR-to-socket send helper.

## Important APIs/Data Structures
- `csum_partial_copy_to_xdr(struct xdr_buf *xdr, struct sk_buff *skb)` copies skb data into an XDR buffer and validates checksum state.
- `xprt_sock_sendmsg(struct socket *sock, struct msghdr *msg, struct xdr_buf *xdr, unsigned int base, rpc_fraghdr marker, unsigned int *sent_p)` sends an XDR buffer to a socket from a byte offset, optionally including a stream record marker.
- The declarations depend on externally defined `struct xdr_buf`, `struct sk_buff`, `struct socket`, `struct msghdr`, and `rpc_fraghdr`.

## Control Flow
This header has no runtime control flow. Its role is compile-time coupling between socket transport implementation files and `socklib.c`.

## Dependencies
The header intentionally includes no other headers beyond its include guard. It expects includers to have the relevant SunRPC, socket, and skb types visible before use.

## Integration Points
Any SunRPC socket transport that needs shared skb-to-XDR copy or XDR-to-socket send behavior includes this header. In this subset, `socklib.c` is the implementation file and other transport users are outside the listed files.

## Risks
- Because the header does not include type definitions itself, include order in callers matters.
- Changes to the function signatures affect all socket transport users and must remain synchronized with `socklib.c`.
- The `sent_p` output contract and `base` offset semantics are defined by implementation behavior, not documented here.

## Test/Build Signals
- Build success of socket transport files that include this header is the main signal.
- Prototype mismatches with `socklib.c` or missing prerequisite type declarations will fail compilation.
- API-level tests are covered by the behavior of `csum_partial_copy_to_xdr` and `xprt_sock_sendmsg` in `socklib.c`.
