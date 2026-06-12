# Research: sources/linux/include/net/af_unix.h

## Purpose
This header defines internal AF_UNIX socket structures and helpers shared by Unix-domain socket implementation code. It exposes the `unix_sock` layout, address reference object, SCM accounting, socket lookup helper, and state-lock macros.

## Important APIs and Data Structures
`unix_get_socket()` returns a `struct unix_sock *` for a file when AF_UNIX support is enabled, otherwise an inline stub returns `NULL`. `struct unix_address` stores a refcounted variable-length `sockaddr_un`. `struct scm_stat` tracks passed file descriptors and Unix fd counts. `struct unix_sock` embeds `struct sock` as its first member and adds address/path, I/O and bind mutexes, peer/listener pointers, graph vertex pointer, spinlock, peer waitqueue, wake entry, SCM stats, in-queue length, recvmsg inq flag, and optional OOB skb. `unix_sk()`, `unix_peer()`, `unix_state_lock()`, and `unix_state_unlock()` are convenience helpers.

## Control Flow
AF_UNIX code casts between generic sockets and `unix_sock`, protects state changes with `unix_state_lock()`, uses mutexes for I/O and bind serialization, tracks peer/listener relationships, and maintains wait queues for peer wakeups. File-based callers can attempt to recover a Unix socket through `unix_get_socket()`.

## Dependencies
The header depends on atomics, mutexes, net/socket types, paths, refcounting, spinlocks, wait queues, generic socket internals, and the Unix socket uAPI. Optional behavior depends on `CONFIG_UNIX` and `CONFIG_AF_UNIX_OOB`.

## Integration Points
It integrates AF_UNIX protocol code with VFS paths, SCM_RIGHTS accounting, generic socket infrastructure, and optional out-of-band data support.

## Risks
`struct sock` must remain the first member for casting assumptions. Peer/listener pointers and wait queues are concurrency-sensitive and require correct locking. The disabled `unix_get_socket()` stub can make callers silently see no socket. OOB state exists only under its Kconfig option.

## Test and Build Signals
Build coverage should include AF_UNIX enabled and disabled, plus optional OOB support. Runtime signals include bind/connect/listen/accept paths, SCM fd accounting, peer wakeups, locking under concurrent send/recv/close, `unix_get_socket()` behavior for socket files, and OOB send/receive when configured.
