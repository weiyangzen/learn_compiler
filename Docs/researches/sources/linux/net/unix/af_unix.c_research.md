# Research: sources/linux/net/unix/af_unix.c

## Purpose
This file is the core Linux AF_UNIX implementation. It registers the PF_UNIX protocol family, implements stream/datagram/seqpacket socket operations, address binding and lookup, connect/listen/accept/socketpair, send/receive paths with credentials and SCM_RIGHTS, poll/ioctl/splice/procfs/BPF iterator support, namespace lifecycle, and integration with BPF sockmap.

## Important APIs/data structures
- `unix_stream_ops`, `unix_dgram_ops`, and `unix_seqpacket_ops` are the `proto_ops` tables exposed to the socket layer.
- `unix_dgram_proto` and `unix_stream_proto` are `struct proto` instances used for socket allocation and optional BPF proto replacement.
- `struct unix_sock` fields used here include peer pointer, address/path, locks (`lock`, `iolock`, `bindlock`), peer wait/wake entries, inflight-GC vertex/listener state, OOB skb, inq length, and SCM stats.
- Address management uses `struct unix_address`, per-net `net->unx.table` hash buckets for abstract/unbound sockets, and global BSD inode buckets for filesystem sockets.
- Exported helpers include `unix_peer_get()`, `unix_inq_len()`, `unix_outq_len()`, `__unix_dgram_recvmsg()`, and `__unix_stream_recvmsg()`.

## Control flow
- `af_unix_init()` initializes BSD socket hash locks, registers the datagram and stream protos, registers PF_UNIX, registers per-net operations, builds BPF proto overlays, and optionally registers the BPF iterator.
- `unix_create()` selects socket ops by type and calls `unix_create1()` to allocate and initialize `struct unix_sock`, default limits, locks, wait queues, destructor, and unbound hash insertion.
- Binding validates AF_UNIX addresses; filesystem bindings create a socket inode and path, while abstract/autobind names are inserted into per-net hash buckets under ordered hash locks.
- Datagram connect/send paths look up peers by pathname or abstract name, enforce peer and LSM permissions, handle asymmetric flow control through `peer_wait`, queue skbs, and manage disconnect/reconnect semantics.
- Stream connect creates a child socket, queues it on the listener receive queue for accept, sets peer pointers/credentials/address inheritance, and handles backlog waiting. Accept dequeues that child and grafts it to the accepted socket.
- Receive paths serialize readers with `iolock`, transfer credentials and SCM_RIGHTS, support `MSG_PEEK`, update in-queue accounting, handle OOB when configured, and expose common internals for BPF wrappers.
- Namespace init creates `/proc/net/unix`, registers the sysctl table, and allocates per-net hash tables; exit frees those structures.

## Dependencies
- Relies on VFS/path APIs for filesystem socket binding and lookup, LSM hooks for AF_UNIX permissions, SCM credential/file passing, skb queues, net namespace/proc/sysctl facilities, BPF cgroup hooks, BPF iterators, and the garbage collector functions from `garbage.c`.
- Uses `af_unix.h` for shared control-block layout, GC hooks, sysctl declarations, BPF update declarations, and diag helper exports.
- Conditional sections depend on `CONFIG_PROC_FS`, `CONFIG_BPF_SYSCALL`, `CONFIG_COMPAT`, and `CONFIG_AF_UNIX_OOB`.

## Integration points
- The socket layer calls the proto_ops tables for bind/connect/accept/sendmsg/recvmsg/poll/ioctl/shutdown/splice/read_skb.
- `garbage.c` is integrated through `unix_prepare_fpl()`, `unix_add_edges()`, `unix_del_edges()`, `unix_update_edges()`, `unix_destroy_fpl()`, `unix_peek_fpl()`, and `unix_schedule_gc()` around SCM_RIGHTS lifetime.
- `diag.c` uses `unix_peer_get()`, `unix_inq_len()`, and `unix_outq_len()` to report socket state.
- `unix_bpf.c` uses the exported internal recvmsg functions and proto update hooks to support sockmap redirection.
- `/proc/net/unix`, `SIOCINQ`, `SIOCOUTQ`, `SIOCUNIXFILE`, and optional BPF iterators expose observability and administration surfaces.

## Risks
- Lock ordering is complex: per-net hash locks, BSD hash locks, unix state locks, receive queue locks, `iolock`, and peer wait locks must follow the documented ordering and lockdep comparison functions.
- SCM_RIGHTS handling must pair attach/detach/stat updates with skb destruction to avoid file reference leaks or premature garbage collection.
- Stream connect/accept uses embryo sockets queued as skbs; races with listener close, backlog waits, and accept must preserve references and wakeups.
- Datagram asymmetric flow control can miss wakeups if peer-wake links are not disconnected on peer changes or close.
- Filesystem binding manipulates dentries and mounts; error paths must unlink newly created socket files and release `unix_address` references.

## Test/build signals
- Functional tests should cover filesystem, abstract, and autobind addresses; stream/listen/accept; socketpair; datagram reconnect/disconnect; seqpacket; credentials; SCM_RIGHTS; poll/ioctl; shutdown; splice; and proc output.
- OOB behavior requires `CONFIG_AF_UNIX_OOB` and should cover `MSG_OOB`, `SIOCATMARK`, EPOLLPRI, and inline/non-inline reads.
- BPF builds should exercise sockmap recv proto replacement and BPF iterator registration.
- Namespace tests should verify `/proc/net/unix`, sysctl registration, hash table allocation/free, and socket cleanup across netns teardown.
