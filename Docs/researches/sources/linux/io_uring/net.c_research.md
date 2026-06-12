# Research: sources/linux/io_uring/net.c

## Purpose
This file implements io_uring networking opcodes: shutdown, send/sendmsg, recv/recvmsg, multishot and bundled receive/send, zero-copy send, zero-copy receive, accept, socket, connect, bind, listen, cleanup, and async msghdr cache freeing.

## Important APIs/Data Structures
Local command structures include `io_shutdown`, `io_accept`, `io_socket`, `io_connect`, `io_bind`, `io_listen`, `io_sr_msg`, and `io_recvzc`. Exported functions include prep/issue pairs for network opcodes, `io_sendmsg_recvmsg_cleanup()`, `io_send_zc_cleanup()`, `io_sendrecv_fail()`, `io_socket_bpf_populate()`, and `io_netmsg_cache_free()`. `io_async_msghdr` from `net.h` carries cached vectors, msghdr, sockaddr storage, control lengths, and multishot receive metadata.

## Control Flow
Prep functions validate SQE fields, copy userspace addresses or msghdrs, import iovecs or fixed-buffer metadata, allocate async msghdr state, set NOWAIT/multishot/poll flags, and configure zero-copy notifications. Issue functions resolve sockets from request files, optionally return `-EAGAIN` for poll-first/nonblocking retry, call kernel socket helpers, process short `MSG_WAITALL` transfers, update provided-buffer state, post multishot auxiliary CQEs, and complete or requeue requests. Accept/socket can install either normal fds or fixed-file slots. Connect tracks in-progress state across retries. Zero-copy send attaches `ubuf_info` from `notif.c`; zero-copy receive delegates to `zcrx`.

## Dependencies
The file depends on kernel networking, compat msghdr handling, filetable/fixed-file install, core io_uring helpers, provided buffers, alloc cache, notification, resource registration, and zero-copy receive support. It uses UAPI networking flags in SQE fields and socket helpers such as `sock_sendmsg()`, `sock_recvmsg()`, `do_accept()`, and `__sys_*_socket/file` functions.

## Integration Points
`opdef.c` maps network opcodes to these prep/issue/cleanup/fail hooks when `CONFIG_NET` is enabled. `kbuf.c` provides buffer selection for recv/send bundle and multishot modes. `notif.c` completes zero-copy send notifications. `io_uring.c` handles retry/poll/io-wq behavior around returned `-EAGAIN`, `IOU_RETRY`, `IOU_REQUEUE`, and `IOU_COMPLETE`.

## Risks
The highest-risk areas are buffer ownership across retries, multishot CQE ordering, short transfer accounting, compat msghdr copying, zero-copy notification lifetime, fixed-file installation error handling, and nonblocking connect state. Many operations transform `-ERESTARTSYS` to `-EINTR`; inconsistent handling would surface ABI differences. Bundle and multishot paths mutate iterators and request flags repeatedly.

## Test/Build Signals
Build is gated by `CONFIG_NET` through `net.h` and `opdef.c`. Runtime signals include send/recv CQE lengths and flags, `IORING_CQE_F_MORE`, `IORING_CQE_F_SOCK_NONEMPTY`, buffer id/more flags, zero-copy notification CQEs, accept multishot behavior, fixed-file socket/accept installs, connect retry completion, and cleanup on failure/cancel. Network selftests should cover compat, buffer-select, bundle, multishot, NOWAIT, poll-first, and zero-copy cases.
