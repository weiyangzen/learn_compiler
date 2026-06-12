# Research: sources/linux/io_uring/net.h

## Purpose
This header declares io_uring networking operation hooks and defines the async message-header cache object used by send/recv implementations.

## Important APIs/Data Structures
`struct io_async_msghdr` contains an `iou_vec` plus a clearable group with fast iovec, control and payload lengths, saved userspace address, `msghdr`, and sockaddr storage when `CONFIG_NET` is enabled. The header declares prep/issue/cleanup/fail APIs for shutdown, send/sendmsg, recv/recvmsg, accept, socket, connect, zero-copy send, bind, listen, BPF socket population, and cache free.

## Control Flow
`opdef.c` calls the declared prep/issue functions per opcode. Cleanup hooks free imported iovecs or flush zero-copy notifications. When networking is disabled, selected helpers compile to no-ops so non-network builds can still compile shared code.

## Dependencies
It depends on kernel networking, uio, io_uring types, and BPF filter UAPI context declarations. Networking declarations are guarded by `CONFIG_NET`.

## Integration Points
This is the public internal bridge between `net.c`, `opdef.c`, core async-data cache management, BPF filter population, and cleanup/failure paths.

## Risks
The clearable portion of `io_async_msghdr` is used by the alloc cache; adding fields outside or inside `struct_group(clear)` changes reuse semantics. Stub behavior under `!CONFIG_NET` must remain sufficient for generic code paths.

## Test/Build Signals
Build should cover `CONFIG_NET=y` and disabled builds. Runtime signals include cache-free behavior, cleanup hooks in `io_cold_defs`, and correct async state reuse between send/recv requests.
