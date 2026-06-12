# Research: sources/linux/net/unix/unix_bpf.c

## Purpose
This file adapts AF_UNIX sockets for BPF sockmap/sk_msg support. It replaces socket proto operations with BPF-aware variants, lets `recvmsg` drain psock ingress messages before falling back to normal AF_UNIX receive paths, and handles proto restoration when sockets leave sockmaps.

## Important APIs/data structures
- `unix_bpf_recvmsg()` is the BPF-aware receive hook installed into replacement protos.
- `unix_dgram_bpf_prot` and `unix_stream_bpf_prot` are cloned proto tables with `close`, `recvmsg`, `sock_is_readable`, and stream `unhash` overrides.
- Saved proto pointers (`unix_dgram_prot_saved`, `unix_stream_prot_saved`) and spinlocks allow rebuilding replacement protos if the base proto changes.
- `unix_dgram_bpf_update_proto()` and `unix_stream_bpf_update_proto()` are called through `struct proto.psock_update_sk_prot`.

## Control flow
- `unix_bpf_build_proto()` initializes BPF proto clones from the base AF_UNIX protos at boot/init.
- On sockmap attach, update functions verify socket type, rebuild the BPF proto if the saved base proto changed, and call `sock_replace_proto()`.
- On restore, update functions restore saved write-space and proto pointers from `sk_psock`.
- `unix_bpf_recvmsg()` rejects OOB, obtains a psock, serializes with the Unix socket `iolock`, drains `sk_msg_recvmsg()` from BPF ingress queues, waits for data if necessary, and falls back to `__unix_dgram_recvmsg()` or `__unix_stream_recvmsg()` when normal receive queue data should be consumed.
- Stream attach stores a held peer socket in `psock->sk_pair` once, so sockmap infrastructure can reason about connected peer lifetime.

## Dependencies
- Requires `CONFIG_BPF_SYSCALL`, BPF/skmsg APIs, AF_UNIX internal receive helpers from `af_unix.c`, and proto declarations from `af_unix.h`.
- Uses `sk_psock`, `sk_msg_recvmsg()`, `sock_map_close`, `sock_map_unhash`, and `sk_msg_is_readable`.

## Integration points
- `af_unix.c` assigns `.psock_update_sk_prot` in `unix_dgram_proto` and `unix_stream_proto` when BPF syscall support is enabled.
- Normal AF_UNIX receive implementations are reused through `__unix_dgram_recvmsg()` and `__unix_stream_recvmsg()` to avoid duplicating socket semantics.
- BPF readiness integrates with poll through `sock_is_readable = sk_msg_is_readable` in replacement protos.

## Risks
- `unix_bpf_recvmsg()` must coordinate psock queues and AF_UNIX receive queues without reordering data; the early fallback when receive queue is nonempty and psock is empty is part of that ordering.
- Waiting drops and reacquires `u->iolock`; state must be rechecked after wakeup.
- Stream `psock->sk_pair` reference must be acquired only once and released after RCU/pending sends by sockmap cleanup, or peer sockets leak.
- OOB is unsupported through the BPF path; callers using `MSG_OOB` receive `-EOPNOTSUPP`.

## Test/build signals
- Build requires `CONFIG_BPF_SYSCALL=y` and should also test stream and datagram AF_UNIX sockets in sockmaps.
- Runtime tests should cover psock ingress receive, fallback to normal receive queues, blocking and nonblocking `recvmsg`, proto restore on map removal, peer lifetime during stream sockmap use, and OOB rejection.
