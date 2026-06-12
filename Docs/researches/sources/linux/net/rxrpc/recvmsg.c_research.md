# Research: sources/linux/net/rxrpc/recvmsg.c

## Purpose
This file implements userspace and kernel-service receive operations for RxRPC calls. It queues calls for socket attention, prioritizes OOB challenge delivery, copies/decrypts DATA into user iterators, advances the receive window, emits terminal control messages, and provides `rxrpc_kernel_recv_data()`.

## Important APIs and Data Structures
Important functions include `rxrpc_notify_socket()`, `rxrpc_recvmsg()`, and `rxrpc_kernel_recv_data()`. Internal helpers include `rxrpc_recvmsg_term()`, `rxrpc_rotate_rx_window()`, `rxrpc_verify_data()`, `rxrpc_recvmsg_user_id()`, `rxrpc_recvmsg_oob()`, and `rxrpc_recvmsg_data()`. Key state includes socket `recvmsg_q`, `recvmsg_oobq`, call `recvmsg_queue`, `rx_pkt_offset`, `rx_pkt_len`, `rx_dec_buffer`, receive window fields, completion state, and `user_mutex`.

## Control Flow
Input paths call `rxrpc_notify_socket()` to queue a call or invoke a kernel callback. `rxrpc_recvmsg()` waits for socket work, handles OOB messages first, dequeues or peeks a call, locks the call against concurrent user operations, emits user-call-id cmsgs, and calls `rxrpc_recvmsg_data()`. DATA receive verifies/decrypts each front skb into a flat buffer, copies bytes to the iterator, handles partial packet consumption, rotates fully consumed packets out of the receive window, and returns whether more data or end-of-record was reached. Completed calls emit ACK/ABORT/error cmsgs and are released on non-peek reads.

## Dependencies
The code depends on socket sleep/locking APIs, skb queues, RxRPC call state helpers, security `verify_packet()` hooks, OOB challenge handling, timestamp delivery, control-message uAPI definitions, and ACK/window poke logic.

## Integration Points
It integrates packet input with userspace `recvmsg()`, kernel services such as AFS or rxperf, security modules for packet verification, OOB handling from `oob.c`, and call lifecycle release/shutdown code. `rxperf.c` uses `rxrpc_kernel_recv_data()` directly.

## Risks
Concurrent `recvmsg()` calls are serialized with `user_mutex`; incorrect requeueing can lose wakeups or refs. `MSG_PEEK` may force re-decryption if it advances to another packet. OOB priority can interrupt normal DATA delivery. Short/excess kernel receives are converted to protocol errors. Decryption buffer lifetime must be reset on verification failure.

## Test and Build Signals
Signals include blocking and nonblocking `recvmsg()` behavior, `MSG_PEEK` correctness, user-call-id and terminal cmsgs, OOB challenge delivery before DATA, receive-window ACK advancement, kernel receive short/excess-data errors, encrypted rxkad/rxgk DATA reads, and clean call release after final packet.
