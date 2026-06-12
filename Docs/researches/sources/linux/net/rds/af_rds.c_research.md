# Research: sources/linux/net/rds/af_rds.c

## Purpose
Implements the AF_RDS socket family core: socket creation/destruction, socket operations, options, polling, address reporting, connect state, info export, and module init/exit.

## Important APIs/Data Structures
- `rds_proto_ops` supplies release, bind, connect, getname, poll, ioctl, setsockopt, getsockopt, sendmsg, and recvmsg operations.
- `rds_proto` defines the kernel protocol object with `struct rds_sock` storage.
- `rds_sock_list`, `rds_sock_lock`, and `rds_sock_count` track sockets for stats/info.
- `rds_release()` tears down receive queues, congestion monitor state, binding, send/RDMA state, notifications, transport reference, and socket references.
- `rds_setsockopt()` handles RDS cancel, MR operations, receive errors, congestion monitor, transport selection, receive timestamping, and RX latency tracing.

## Control Flow
Module init seeds a generation number, initializes bind/connection/thread/sysctl/stats/page subsystems, registers the proto and AF_RDS family, then registers info callbacks. Socket creation permits only `SOCK_SEQPACKET` with protocol zero, allocates a `struct rds_sock`, initializes locks/queues/RDMA trees/options, and links it into the global socket list.

`connect()` records peer IPv4 or IPv6 address/port after validation, including link-local scope checks. `bind()` is implemented in `bind.c`. `poll()` reports receive data, congestion updates, notifications, zerocopy completions, send buffer space, and errors. Release orphans the socket, clears queues and binding, removes it from monitoring/listing, drops transport references, and releases the underlying sock.

Info callbacks iterate sockets and receive queues for IPv4 and IPv6 visibility. Module exit unregisters sockets/proto and tears subsystems down in reverse order.

## Dependencies
Depends on RDS core helpers in adjacent files, Linux socket/proto APIs, IPv4/IPv6 address helpers, RDMA memory region option handlers, congestion management, stats/sysctl/info subsystems, and transport registry functions.

## Integration Points
Registers `PF_RDS` with `sock_register()`. Delegates bind to `rds_bind()`, send/receive to `rds_sendmsg()`/`rds_recvmsg()`, and transport selection to `rds_trans_get()` or preferred lookup. Info options are exposed through `rds_info_register_func()`.

## Risks
Release races with receive paths are mitigated by `sock_orphan()`, `SOCK_DEAD`, and receive locks. Transport selection is blocked after binding/connection state exists. Poll congestion behavior is intentionally historical and can wake broad sets of waiters. IPv6 scope validation is easy to regress because connect and bind share `rs_bound_scope_id`.

## Test/Build Signals
Build requires `CONFIG_RDS` and INET. Runtime signals include AF_RDS socket creation rejection for wrong type/protocol, IPv4/IPv6 connect validation, bind plus getname, RDS socket options, congestion monitor poll wakeups, MR option delegation, info getsockopts, clean release with no list leaks, and module init unwind on injected failures.
