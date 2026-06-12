# Research: sources/linux/drivers/md/dm-log-userspace-transfer.c

## Purpose
`dm-log-userspace-transfer.c` provides the kernel-to-userspace communication layer for the userspace dirty-log implementation. It sends `dm_ulog_request` messages over the kernel connector/netlink interface and matches asynchronous replies back to blocked callers.

## Important APIs/Data Structures
The public API is `dm_consult_userspace()`, plus `dm_ulog_tfr_init()` and `dm_ulog_tfr_exit()`. Static state includes `dm_ulog_seq`, a connector callback ID, a global mutex protecting preallocated send buffers, and `receiving_list`, which contains stack-allocated `struct receiving_pkg` entries for callers awaiting replies. `prealloced_cn_msg` and `prealloced_ulog_tfr` share one 512-byte allocation to avoid repeated allocation on the send path.

## Control Flow
`dm_consult_userspace()` validates payload size, serializes access to the preallocated request buffer, fills UUID/LUID/type/data/sequence fields, links a receive package into `receiving_list`, sends the connector message, and waits up to `DM_ULOG_RETRY_TIMEOUT`. Timeouts and `-EAGAIN` responses resend the request with a new sequence. `cn_ulog_callback()` validates `CAP_SYS_ADMIN`, distinguishes ACK-only messages from request replies, and calls `fill_pkg()` under the receive-list spinlock to copy data, set errors, and complete the waiter.

## Dependencies
The file depends on Linux connector/netlink (`linux/connector.h`, `net/sock.h`), completions, mutexes, spinlocks, Device Mapper logging, and `linux/dm-log-userspace.h` for wire-format request definitions and request masks. It is directly included by the userspace dirty-log module through `dm-log-userspace-transfer.h`.

## Integration Points
The userspace dirty-log base file calls `dm_consult_userspace()` for all daemon operations and initializes this layer before registering the dirty-log type. Userspace must subscribe to connector ID `CN_IDX_DM/CN_VAL_DM_USERSPACE_LOG` and return matching sequence numbers. Kernel replies are correlated only by sequence, so the sequence assignment and receive-list lifetime are core integration contracts.

## Risks
Connector/netlink delivery is unreliable, so the code retries forever on timeout or `-EAGAIN`. All sends share one preallocated buffer under `dm_ulog_lock`, limiting concurrency. The maximum payload is bounded by `DM_ULOG_PREALLOCED_SIZE` minus connector/request overhead. `fill_pkg()` writes through caller-provided `rdata_size` and `rdata`; callers must pass buffers sized for the expected daemon response.

## Test/Build Signals
Build requires connector support and the userspace log request definitions. Runtime signals include callback registration by `cn_add_callback()`, successful request/reply round trips, timeout retry warnings for missing replies, `-ENOSPC` logging on undersized response buffers, and clean callback removal/freeing in `dm_ulog_tfr_exit()`.
