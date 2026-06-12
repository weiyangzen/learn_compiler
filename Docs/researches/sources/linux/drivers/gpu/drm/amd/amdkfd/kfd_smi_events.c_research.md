# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.c

## Purpose

This file implements the KFD SMI event delivery endpoint. It lets a process open an anonymous file descriptor, subscribe to a bitmask of SMI events, and read formatted event records from a per-client FIFO. It is used to surface GPU reset, thermal throttling, VM fault, SVM page fault, migration, queue eviction/restore, unmap, and process start/end events.

## Important APIs and Data Structures

- `struct kfd_smi_client` is the per-file state: list node on `kfd_node::smi_clients`, `kfifo` buffer, wait queue, enabled-event bitmask, owning `kfd_node`, spinlock, RCU head, creator PID, and `CAP_SYS_ADMIN` status.
- `kfd_smi_event_open()` allocates a client, installs it into the node client list, and returns an `anon_inode_getfd()` descriptor.
- File operations are `kfd_smi_ev_poll()`, `kfd_smi_ev_read()`, `kfd_smi_ev_write()`, and `kfd_smi_ev_release()`.
- Event producers are exported-style KFD functions such as `kfd_smi_event_update_gpu_reset()`, `kfd_smi_event_page_fault_start()`, `kfd_smi_event_migration_end()`, and `kfd_smi_event_process()`.
- `KFD_MAX_KFIFO_SIZE` caps both FIFO allocation and read buffer size at 8192 bytes.

## Control Flow

Opening allocates `struct kfd_smi_client`, initializes the FIFO/waitqueue/spinlock, records `current->tgid`, records whether the opener is admin, links the client under `dev->smi_lock` using RCU, then creates an anonymous read/write fd. On fd creation failure, it removes the RCU list entry, synchronizes RCU, and frees the FIFO and client.

Clients subscribe by writing a `uint64_t` event mask to the fd. Reads copy FIFO data into a temporary kernel buffer while holding the client spinlock, release the lock, then copy to user memory. Poll waits on the per-client wait queue and reports readable state when the FIFO is non-empty.

Event functions format a message beginning with the event id, then call `add_event_to_kfifo()`. That function walks `dev->smi_clients` under `rcu_read_lock()`, filters by PID and event bit, appends the formatted bytes under the client lock if space is available, and wakes waiters.

Release removes the client from the node list under `dev->smi_lock` and frees it after an RCU grace period via `call_rcu()`.

## Dependencies

The file depends on Linux poll, waitqueue, anon inode, kfifo, spinlock, RCU, user-copy, and capability helpers. It consumes KFD ioctl event constants and format macros from `uapi/linux/kfd_ioctl.h`. It also calls AMDGPU helpers for reset descriptions, VM task info, and thermal throttling counters, and KFD process lookup helpers for queue-restore rescheduling.

## Integration Points

KFD ioctl handling can expose `kfd_smi_event_open()` to userspace. SVM code uses the page fault, migration, queue eviction/restore, and unmap event helpers. Reset and thermal paths call the reset/throttle helpers. VM fault reporting uses AMDGPU VM PASID task lookup, and process lifecycle reporting uses `drm_priv_to_vm()` task info. The client list must be initialized on `struct kfd_node`.

## Risks

FIFO overflow silently drops individual events except for a debug log. The event filter allows non-admin clients to receive only same-PID targeted events when `pid` is supplied; events sent with PID zero are broadcast to subscribers, so caller choice of PID is security-relevant. `kfd_smi_ev_read()` returns `-EAGAIN` when empty even for blocking fds, so userspace must poll or retry. Event messages are text formatted and bounded by `KFD_SMI_EVENT_MSG_SIZE`, so format changes can affect consumers.

## Test and Build Signals

Build coverage requires `kfd_smi_events.h`, KFD ioctl event format macros, and the node fields `smi_clients`, `smi_lock`, and `reset_seq_num`. Runtime signals include successful SMI fd creation, event-mask writes returning eight bytes, poll wakeups after producer calls, readable event text with expected event IDs, no use-after-free under concurrent close/event delivery, and expected drop behavior when the FIFO is full.
