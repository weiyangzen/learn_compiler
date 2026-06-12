# Research: sources/linux/fs/autofs/waitq.c

## Purpose
This file implements autofs wait queues and daemon notification. It serializes mount and expire requests, sends protocol packets over the daemon pipe, handles daemon replies, and tears down waits during catatonic shutdown.

## Important APIs/Data Structures
Exported functions are `autofs_catatonic_mode`, `autofs_wait`, and `autofs_wait_release`. The core structure is `struct autofs_wait_queue`, keyed by `struct qstr` and containing a token, waitqueue head, requester ids, uid/gid, status, and reference counter. `autofs_next_wait_queue` provides global tokens.

## Control Flow
`autofs_wait` validates daemon state, pid namespace reachability, and dentry legality, builds a request name, takes `wq_mutex`, either joins an existing wait or creates a new wait record, and notifies the daemon with a v4 or v5 packet. Waiters sleep until `name.name` is cleared. The daemon calls `autofs_wait_release` via ioctl to unlink the wait, set status, free the request name, and wake sleepers. Catatonic mode marks all waits failed, wakes them, closes the pipe, and prevents future waits.

## Dependencies
It depends on kernel pipe writes through `__kernel_write`, signal handling for SIGPIPE suppression, task pid namespace conversion, autofs protocol packet definitions, mutexes, wait queues, and daemon pipe setup from `inode.c`.

## Integration Points
`root.c` uses `autofs_wait` for mount and expire waits and exposes `autofs_wait_release` via `AUTOFS_IOC_READY`/`AUTOFS_IOC_FAIL`. `expire.c` uses it for synchronous expire notifications. `inode.c` invokes catatonic mode during superblock teardown.

## Risks
Concurrency risk is high: wait counters must balance creator, joiners, and daemon release; `autofs_notify_daemon` deliberately unlocks `wq_mutex`; and catatonic shutdown can race with active requests. Packet type selection must match protocol version and mount type or userspace will misinterpret requests.

## Test/Build Signals
Runtime signals include one daemon packet for duplicate concurrent requests, wait release waking all sleepers with the intended status, SIGPIPE not leaking to unrelated kernel paths, and catatonic unmount returning `-ENOENT` to outstanding and future waits.
