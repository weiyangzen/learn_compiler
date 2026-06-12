# Research: sources/linux/drivers/vhost/vhost.c

## Purpose
`vhost.c` is the shared vhost core used by kernel virtio backends. It manages vhost device ownership, worker execution, virtqueue polling, generic vhost/vring ioctls, descriptor translation, IOTLB messages, dirty logging, used-ring updates, and guest notifications.

## Important APIs/Data Structures
- `struct vhost_dev`, `struct vhost_virtqueue`, `struct vhost_poll`, `struct vhost_work`, and `struct vhost_worker` are defined in `vhost.h` and operated on here.
- Initialization/lifetime APIs include `vhost_dev_init()`, `vhost_dev_set_owner()`, `vhost_dev_stop()`, `vhost_dev_cleanup()`, `vhost_dev_reset_owner_prepare()`, and `vhost_dev_reset_owner()`.
- Poll/work APIs include `vhost_work_init()`, `vhost_poll_init()`, `vhost_poll_start()`, `vhost_poll_stop()`, `vhost_poll_queue()`, `vhost_vq_work_queue()`, and `vhost_dev_flush()`.
- Ioctl APIs include `vhost_dev_ioctl()`, `vhost_vring_ioctl()`, and `vhost_worker_ioctl()`.
- Descriptor and ring APIs include `vhost_get_vq_desc_n()`, `vhost_get_vq_desc()`, `vhost_discard_vq_desc()`, `vhost_add_used()`, `vhost_add_used_n()`, `vhost_add_used_and_signal()`, `vhost_enable_notify()`, and `vhost_disable_notify()`.
- IOTLB/message APIs include `vhost_chr_read_iter()`, `vhost_chr_write_iter()`, `vhost_init_device_iotlb()`, `vq_meta_prefetch()`, `vhost_new_msg()`, `vhost_enqueue_msg()`, and `vhost_dequeue_msg()`.
- Dirty logging APIs include `vhost_log_access_ok()` and `vhost_log_write()`.

## Control Flow
Backends call `vhost_dev_init()` with their vq array, queue limits, worker policy, and optional IOTLB message handler. This resets every vq, sets default feature/endian state, initializes mutexes and poll objects, and prepares shared wait queues and worker indexes.

`VHOST_SET_OWNER` calls `vhost_dev_set_owner()`, attaches the current mm, allocates per-vq iovec/log/head buffers, creates the default worker when `use_worker` is true, and attaches all vqs to that worker. Other generic device ioctls require the same owner mm. Memory-table ioctls build a `vhost_iotlb` from userspace memory regions and publish it to each vq. Log ioctls install dirty-log base and eventfd contexts.

Vring ioctls validate queue indexes, then set queue size/address/base, install kick/call/error eventfds, start/stop polling when kicks change, configure busy-loop timeout, and optionally handle legacy endian controls. Backend-specific drivers call these from their default ioctl paths.

When a kick event arrives, `vhost_poll_wakeup()` either runs the work inline for no-worker devices or queues `vhost_work` to the vq's worker. Worker loops drain lockless lists, clear queued flags, run callbacks, and support flushing through a synthetic completion work item.

Descriptor fetching validates the available index, reads the head descriptor, follows direct or indirect descriptor chains, translates guest addresses through the memory table or device IOTLB, enforces out-before-in ordering, records dirty-log ranges for writable descriptors, advances `last_avail_idx` and `next_avail_head`, and returns the descriptor head. Completion writes used-ring entries, updates used index with barriers, dirty-logs used-ring writes when enabled, and signals call eventfds only when notification rules require it.

IOTLB character writes parse v1/v2 messages, optional ASID, and dispatch to either the backend handler or the generic handler. Misses enqueue read-list messages for userspace, reads return them and keep miss messages on a pending list until an update covers them.

## Dependencies
- Linux eventfd, poll, file, waitqueue, kthread/vhost-task, cgroup, mm, uio, highmem, xarray, RCU, kcov, and module APIs.
- `linux/vhost.h` and vring/virtio definitions for ioctl ABI, feature bits, descriptor formats, and IOTLB messages.
- Backend drivers in this subset depend on this file for almost all common control-plane and ring operations.

## Integration Points
- Exported symbols are consumed by `net.c`, `scsi.c`, `test.c`, and `vdpa.c`.
- Userspace ABI is exposed indirectly through backend file operations that delegate to `vhost_dev_ioctl()`, `vhost_vring_ioctl()`, `vhost_chr_read_iter()`, `vhost_chr_write_iter()`, and `vhost_chr_poll()`.
- Worker-management ioctls allow supported backends to create extra workers and attach specific vrings.
- IOTLB support integrates with access-platform devices and backends that provide custom mapping handlers, especially vDPA.

## Risks
- Owner/mm lifetime and worker lifetime are tightly coupled; cleanup must stop polling, flush workers, free eventfds/files, destroy workers, and detach mm in the right order.
- Descriptor translation must defend against descriptor loops, invalid heads, indirect descriptor nesting, out-after-in chains, IOTLB misses, and iovec exhaustion.
- Memory barriers around avail/used indexes and notification suppression are critical for virtqueue correctness.
- Dirty logging writes into userspace bitmaps and must avoid overflow, invalid access, and missing IOTLB/HVA translations.
- Multi-worker reassignment uses RCU and worker mutexes; missed synchronization can leave work on an old worker after vq migration or free.
- Generic IOTLB miss handling can stall queues if userspace does not read and resolve misses.

## Test/Build Signals
- Build coverage is required by every vhost backend module in this subset.
- Core runtime tests should exercise owner setup/reset, memory table replacement, vring size/address/base setup, kick/call/error eventfds, worker creation/attachment/free, and cleanup after active queues.
- Descriptor tests should cover direct, indirect, in-order, malformed, looping, out-after-in, and IOTLB-miss cases.
- Logging tests should enable `VHOST_F_LOG_ALL`, used-ring logging, log eventfds, and memory-table edge cases.
- Concurrency tests should stress poll start/stop, backend teardown, worker reassignment, IOTLB updates racing with queue processing, and signals/nonblocking reads of the IOTLB message fd.
