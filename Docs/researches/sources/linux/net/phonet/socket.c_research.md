# Research: sources/linux/net/phonet/socket.c

## Purpose

`socket.c` provides shared Phonet socket operations, object/port hashing, autobind/connect/listen/accept glue, resource binding, polling, ioctl handling, and procfs seq output used by both datagram and pipe transports.

## Important APIs and Data Structures

The file maintains `pnsocks`, a 16-bucket RCU hash of bound Phonet sockets, and `pnres`, a 256-entry global resource table. Exported APIs include `pn_sock_init()`, `pn_find_sock_by_sa()`, `pn_deliver_sock_broadcast()`, `pn_sock_hash()`, `pn_sock_unhash()`, `pn_sock_get_port()`, `pn_find_sock_by_res()`, `pn_sock_bind_res()`, `pn_sock_unbind_res()`, and `pn_sock_unbind_all_res()`. It defines `phonet_dgram_ops` and exported `phonet_stream_ops`.

## Control Flow

Binding validates `sockaddr_pn`, checks local address availability, allocates or verifies a port under `port_mutex`, sets address/resource fields, then hashes the socket. Autobind binds an anonymous address/port. Connect autobinds, stores remote object/resource, dispatches protocol connect, and waits for TCP-like state transitions. Listen autobinds and sets `TCP_LISTEN`; accept delegates to protocol accept and grafts the returned socket. Sendmsg autobinds then calls the protocol send method. Resource ioctls bind resources in `pnres` for init net only. Proc seq operations walk socket and resource tables.

## Dependencies

The file depends on Phonet address lookup from `pn_dev.c`, protocol-specific methods from `datagram.c` and `pep.c`, sysctl port range from `sysctl.c`, RCU socket hash helpers, TCP state constants, procfs, and kernel capability checks.

## Integration Points

`af_phonet.c` uses socket/resource lookup for RX delivery. Datagram and pipe protos reuse these generic operations. `/proc/net/phonet` and `/proc/net/pnresource` expose state initialized by `pn_dev.c`.

## Risks

Autobind and state transitions are fragile because protocol methods may return `-EINVAL` for multiple reasons; the code includes an explicit guard to avoid treating failed autobind as already bound when the port is zero. Resource binding is init-net-only and privileged. The snapshot includes a duplicated `pn_sock_seq_next()` signature line, which should be caught by compilation and signals possible source corruption.

## Test and Build Signals

Tests should cover bind/autobind, local address validation, port exhaustion across configured ranges, connect/listen/accept for pipe sockets, datagram send autobind, resource bind/unbind permissions, broadcast delivery, proc output, and RCU teardown on socket close.
