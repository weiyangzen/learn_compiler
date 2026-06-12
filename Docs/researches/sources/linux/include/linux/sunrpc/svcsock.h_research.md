# Research: sources/linux/include/linux/sunrpc/svcsock.h

## Purpose
Declares the socket-backed SUNRPC server transport and socket receive/send lifecycle helpers.

## Important APIs/data structures
`struct svc_sock` embeds `svc_xprt` and tracks socket pointers, saved callbacks, send bio_vecs, TCP record marker/length state, page fragment cache, handshake completion, and receive pages. APIs include `svc_recv()`, `svc_send()`, `svc_addsock()`, `svc_init_xprt_sock()`, and `svc_cleanup_xprt_sock()`.

## Control flow
Socket transports install callbacks, receive datagrams or TCP record fragments into request pages, expose record length/final-fragment helpers, dispatch through generic service processing, and send replies through the socket.

## Dependencies
Depends on generic service and service transport headers, sockets, sock callbacks, bio_vecs, page fragments, completions, and RPC stream-fragment constants.

## Integration points
Used by UDP/TCP SUNRPC servers including NFSD and lockd, and by service transport registration for socket classes.

## Risks
TCP record reassembly, callback restoration, page-array sizing, and handshake completion are race-prone. Fragment marker parsing must mask final-bit and length correctly.

## Test/build signals
NFSD over TCP/UDP, fragmented TCP RPC calls, socket add/remove paths, TLS/handshake interactions, and KASAN reports for receive pages are useful signals.
