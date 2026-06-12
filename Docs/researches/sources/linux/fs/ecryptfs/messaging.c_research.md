# Research: sources/linux/fs/ecryptfs/messaging.c

## Purpose

`messaging.c` implements the in-kernel side of eCryptfs communication with the userspace daemon. It manages message contexts, daemon lookup by effective UID, request delivery, response matching, timeout handling, and messaging subsystem initialization/cleanup.

## Important APIs/Data Structures

- `ecryptfs_msg_ctx_arr` is the fixed-size array of message contexts configured by `ecryptfs_message_buf_len`.
- Free and allocated context lists are protected by `ecryptfs_msg_ctx_lists_mux`.
- `ecryptfs_daemon_hash` maps current effective UID hashes to daemon objects and is protected by `ecryptfs_daemon_hash_mux`.
- `ecryptfs_spawn_daemon()` creates a daemon record for a miscdev open file.
- `ecryptfs_exorcise_daemon()` removes a daemon and returns queued message contexts to the free list.
- `ecryptfs_send_message()` allocates a pending context and sends a request through `ecryptfs_send_miscdev()`.
- `ecryptfs_process_response()` copies a userspace response into the matching pending context and wakes the sleeping task.
- `ecryptfs_wait_for_response()` sleeps until response completion or timeout, then returns the context to the free list.

## Control Flow

Initialization sizes the daemon hash from `ecryptfs_number_of_users`, allocates and initializes the daemon hash buckets, allocates the message-context array, places every context on the free list, and initializes the misc device.

Sending locks the daemon hash, finds a daemon for the caller's effective UID, takes a free message context, marks it pending with a monotonically increasing counter, and passes the payload to the miscdev send path. Waiting then sleeps interruptibly in timeout-sized chunks until `ecryptfs_process_response()` changes the context state to done or the timeout reaches zero.

Response processing validates the context index and sequence counter from userspace, duplicates the response message into the pending context, marks it done, and wakes the original task. Cleanup frees all context messages, removes daemons, frees the hash, and destroys the misc device.

## Dependencies

This file depends on scheduler sleep/wakeup APIs, mutex/list/hlist helpers, UID and namespace helpers, overflow-safe allocation helpers through `struct_size()`, and miscdev functions declared in `ecryptfs_kernel.h` but implemented outside this file.

## Integration Points

`keystore.c` uses `ecryptfs_send_message()` and `ecryptfs_wait_for_response()` for private-key decrypt/encrypt operations involving userspace. Miscdev code outside this listed set calls `ecryptfs_spawn_daemon()`, `ecryptfs_process_response()`, and `ecryptfs_exorcise_daemon()` as daemon processes connect, write responses, and disconnect. `main.c` initializes and releases the messaging subsystem.

## Risks

The design relies on correct context state transitions and sequence matching; otherwise a response could wake the wrong task or be rejected. Free-list exhaustion returns `-ENOMEM` and can block key operations. Daemon teardown drops queued messages, which can make in-flight cryptographic operations fail. Timeouts return `-ENOMSG`; callers often map this to I/O failure. The listed snapshot has a duplicated `goto unlock;` line in an allocation error path, which is harmless but indicates local source duplication.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_ECRYPT_FS_MESSAGING` and correct miscdev prototypes. Runtime tests should cover daemon connect/disconnect per effective UID, request/response success, response with bad index or sequence, wait timeout without daemon response, free-list exhaustion with small `ecryptfs_message_buf_len`, daemon teardown with queued messages, and module unload cleanup while daemons exist.
