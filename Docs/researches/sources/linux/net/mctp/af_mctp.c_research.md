# Research: sources/linux/net/mctp/af_mctp.c

## Purpose
`af_mctp.c` implements the PF_MCTP datagram socket family, including bind/connect/send/receive, socket options, tag-allocation ioctls, socket key lifecycle, protocol registration, and MCTP subsystem init/exit.

## Important APIs/Data Structures
- Socket ops: `mctp_bind()`, `mctp_connect()`, `mctp_sendmsg()`, `mctp_recvmsg()`, `mctp_setsockopt()`, `mctp_getsockopt()`, and `mctp_ioctl()`.
- Protocol structures: `mctp_dgram_ops`, `mctp_proto`, and `mctp_pf`.
- Tag management helpers allocate/drop manual tags through `SIOCMCTPALLOCTAG{,2}` and `SIOCMCTPDROPTAG{,2}`.
- `struct mctp_sock` tracks bind type/local/peer/net, extended-address option state, per-socket keys, and the expiry timer.

## Control Flow
- Bind validates sockaddr padding/family/capability, normalizes `MCTP_NET_ANY` for specific local EIDs, reconciles prior connect peer state, and hashes the socket.
- Connect stores a receive-peer filter for future bind lookup and rejects tag-bearing or IC-bit addresses.
- Send validates destination sockaddr and tag bits, resolves a route or direct extended hardware address, allocates an skb with type byte plus payload, sets MCTP control block network id, then calls `mctp_local_output()`.
- Receive pops the type byte, copies payload to userspace, populates sockaddr fields from the MCTP header/control block, and optionally includes extended address data.
- Init registers PF_MCTP sockets, protocol memory accounting, routes, neighbours, and device support with unwind on failures.

## Dependencies
- Uses Linux socket, skb, capability, compat ioctl, and user-copy APIs.
- Depends on `route.c` for route lookup, local output, destination release, tag allocation, and key unref.
- Depends on `device.c` for key release and on `neigh.c`/`route.c`/`device.c` init ordering.
- Includes MCTP trace events and optionally includes `test/sock-test.c`.

## Integration Points
- Userspace reaches this file through `socket(AF_MCTP, SOCK_DGRAM, 0)`.
- Route input delivers skbs to sockets through `sock_queue_rcv_skb()`, then receive decodes them here.
- Tag key lifecycle is shared with route fragment/reassembly paths and device flow callbacks.

## Risks
- Bind conflict detection is net/type/local/peer sensitive; wildcard semantics must stay aligned with route lookup.
- Manual tag ioctls require precise lock ordering: net keys lock before individual key locks.
- Send mutates `addr->smctp_network` when resolving `MCTP_NET_ANY`; callers must treat message name memory as writable kernel-side data.
- Capability checks (`CAP_NET_BIND_SERVICE`, `CAP_NET_RAW`) gate key operations and sending.

## Test/Build Signals
- KUnit `mctp-sock` tests cover extended-address send/receive and bind conflicts.
- Init failure paths exercise cleanup ordering at build/runtime when dependencies fail.
- `BUILD_BUG_ON()` checks UAPI tag definitions against header flags.
