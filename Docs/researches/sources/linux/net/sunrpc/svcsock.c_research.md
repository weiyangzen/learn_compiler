# Research: sources/linux/net/sunrpc/svcsock.c

## Purpose
`svcsock.c` implements the socket-backed server transport classes for SunRPC. It adapts kernel TCP and UDP sockets into `struct svc_xprt` instances, handles listener setup, accepted TCP connections, UDP datagram receive/reply paths, TCP record-fragment receive/reply paths, TLS handshake integration, socket callbacks, buffer sizing, and cleanup.

## Important APIs/data structures
- `svc_init_xprt_sock()` and `svc_cleanup_xprt_sock()` register and unregister the TCP and UDP `svc_xprt_class` instances.
- `svc_addsock()` imports a caller-provided socket file descriptor into an RPC service and returns a textual listener name.
- `svc_udp_ops` and `svc_tcp_ops` provide the transport hooks: create, receive, send, detach, free, write-space checks, and TCP accept/handshake behavior.
- `struct svc_sock` wraps `struct svc_xprt` with a kernel `socket`, original socket callbacks, send `bio_vec` arrays, TCP fragment marker state, cached partial TCP pages, and TLS handshake completion state.
- UDP receive uses `struct sk_buff` directly where possible and stores it in `rq_xprt_ctxt` until `svc_udp_release_ctxt()` consumes it.
- TCP receive tracks `sk_marker`, `sk_tcplen`, and `sk_datalen` to assemble ONC RPC record fragments across repeated scheduler calls.

## Control flow
- Listener creation flows through `svc_create_socket()` or `svc_addsock()`, then `svc_setup_socket()`, which registers rpcbind state when needed, installs socket callbacks, initializes a UDP or TCP transport, and returns the embedded `svc_xprt`.
- UDP input starts when `svc_data_ready()` sets `XPT_DATA` and enqueues the transport. `svc_udp_recvfrom()` peeks control data, receives the datagram, records source and destination addresses, copies or references payload data, updates stats, marks secure source ports, and calls `svc_xprt_received()`.
- UDP replies pass through `svc_udp_sendto()`, which releases the receive skb context, builds packet-info control data from the request destination address, converts the response `xdr_buf` into `bio_vec` entries, and sends it under `xpt_mutex`.
- TCP listeners use `svc_tcp_listen_data_ready()` and `svc_tcp_accept()` to accept sockets, restore inherited callbacks, call `svc_setup_socket()` for the accepted endpoint, and set local/remote addresses.
- TCP input uses `svc_tcp_read_marker()` to collect the four-byte record marker, `svc_tcp_read_msg()` to fill request pages, `svc_tcp_save_pages()`/`svc_tcp_restore_pages()` to preserve partial records, and `svc_tcp_recvfrom()` to return complete RPC calls or route callback replies to `receive_cb_reply()`.
- TCP output uses `svc_tcp_sendto()` to prepend an RPC record marker and `svc_tcp_sendmsg()` to splice the marker plus response `xdr_buf` pages to the socket.
- TLS-capable TCP endpoints call `svc_tcp_handshake()` via the transport ops. The completion callback sets `XPT_TLS_SESSION` and optionally `XPT_PEER_AUTH`; failure or timeout schedules close.

## Dependencies
- Core service transport APIs from SunRPC headers: `svc_xprt_init`, `svc_xprt_enqueue`, `svc_xprt_received`, `svc_register`, `svc_add_new_perm_xprt`, and `svc_xprt_deferred_close`.
- Kernel socket APIs: `sock_recvmsg`, `kernel_recvmsg`, `skb_recv_udp`, `sock_sendmsg`, `kernel_accept`, `kernel_bind`, `kernel_listen`, `kernel_getsockname`, and `kernel_getpeername`.
- IPv4/IPv6 ancillary data and address helpers for packet-info receive and reply source selection.
- XDR helpers, especially `xdr_buf_to_bvec()`, and server page management helpers such as `svc_rqst_page_release()`.
- TLS handshake APIs from `net/handshake.h` and TLS record helpers for alert and EOR handling.
- Tracepoints in `trace/events/sock.h` and `trace/events/sunrpc.h`.

## Integration points
- Registered TCP and UDP classes are discovered by the generic service transport layer and used by NFS server and other RPC services.
- `svc_addsock()` is exported for service code that accepts externally opened listener sockets.
- Socket readiness callbacks bridge network events into the SunRPC service scheduler by setting transport flags and enqueuing work.
- TCP callback replies integrate with the client backchannel by looking up requests on `xpt_bc_xprt` and completing them with `xprt_complete_rqst()`.
- Buffer-size changes are coordinated through `svc_sock_update_bufs()`, which marks permanent service sockets for resizing on next receive.

## Risks
- The source snapshot contains apparent malformed fragments, including a duplicated `else` in `svc_tcp_recvfrom()` and an extra comment terminator in `svc_tcp_handshake()`. These are direct build risks.
- TCP partial receive state is page-owning state; any missed `svc_tcp_save_pages()`, `svc_tcp_restore_pages()`, or `svc_tcp_clear_pages()` transition can leak pages or corrupt request buffers.
- Socket callbacks rely on `sk_user_data`, memory barriers, and callback restoration during detach; ordering mistakes can lead to use-after-free.
- UDP zero-copy skb use requires `rq_xprt_ctxt` to be released exactly once.
- TLS handshakes currently block a service thread up to `SVC_HANDSHAKE_TO`, which can affect capacity under handshake stalls.
- Ancillary destination-address handling is required for multihomed UDP replies; unknown or missing control messages cause drops.

## Test/build signals
- Build should compile both IPv4-only and IPv6-enabled configurations, plus `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_SUNRPC_BACKCHANNEL`, and TLS handshake-enabled builds.
- Runtime signals include successful rpcbind registration, listener names from `svc_addsock()`, `netudpcnt`, `nettcpconn`, and `nettcpcnt` stat increments, and tracepoints such as `svcsock_udp_recv`, `svcsock_tcp_recv`, and `svc_tls_*`.
- UDP tests should verify reply source address selection on multihomed IPv4 and IPv6 sockets.
- TCP tests should cover partial record markers, oversized record rejection, callback replies, short sends, listener accept, and disconnect cleanup.
