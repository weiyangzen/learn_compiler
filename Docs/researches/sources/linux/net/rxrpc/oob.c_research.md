# Research: sources/linux/net/rxrpc/oob.c

## Purpose
This file implements out-of-band RxRPC message handling, currently centered on security challenges that require application or kernel-service responses. It queues OOB skbs to sockets, exposes dequeue/query/free helpers to kernel users, and parses userspace `sendmsg()` control messages for challenge responses or rejection.

## Important APIs and Data Structures
`enum rxrpc_oob_command` and `struct rxrpc_oob_params` describe userspace OOB response requests. Socket queues include `recvmsg_oobq` for delivered OOB messages and `pending_oobq` as an RB tree of messages waiting for a response by OOB id. Public helpers include `rxrpc_notify_socket_oob()`, `rxrpc_add_pending_oob()`, `rxrpc_sendmsg_oob()`, `rxrpc_kernel_query_oob()`, `rxrpc_kernel_dequeue_oob()`, `rxrpc_kernel_free_oob()`, `rxrpc_kernel_query_challenge()`, and `rxrpc_kernel_reject_challenge()`.

## Control Flow
Security code posts an OOB skb with `rxrpc_notify_socket_oob()`, which assigns a monotonically increasing `oob_id`, queues it, notifies kernel app ops or wakes userspace. `recvmsg()` later reports `RXRPC_OOB_ID` and challenge data, and non-peek reads add the skb to the pending-response tree. `sendmsg()` with `SOL_RXRPC` control messages parses `RXRPC_OOB_ID`, `RXRPC_RESPOND`, optional `RXRPC_ABORT`, and optional `RXRPC_RESP_RXGK_APPDATA`; the matching pending skb is removed and passed to the security module response hook or converted into a connection abort.

## Dependencies
This code depends on socket locking, skb refcounting, RB trees, `struct rxrpc_skb_priv` challenge metadata, RxRPC connection abort logic, security hooks, and uAPI control-message definitions in `linux/rxrpc.h`.

## Integration Points
It connects receive-side challenge delivery in `recvmsg.c` with security modules (`rxkad`, `rxgk`) and with kernel consumers through `include/net/af_rxrpc.h` APIs. It also integrates with socket wakeups and application callback operations.

## Risks
OOB skbs carry connection references that must be freed with the correct path. The RB tree assumes monotonically increasing ids and no wrap. Socket lock release around response processing is intentional but requires the skb to be removed/refheld correctly. Userspace control-message ordering and lengths are strict; malformed cmsgs return errors.

## Test and Build Signals
Validation signals include receiving challenges via `recvmsg()`, OOB id control messages, successful userspace and kernel challenge responses, abort-based challenge rejection, no leaked connection refs after OOB free, duplicate or missing OOB id failures, and `CONFIG_RXGK` appdata response paths when enabled.
