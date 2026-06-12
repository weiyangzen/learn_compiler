# Research: sources/linux/kernel/relay.c

## Purpose
`relay.c` implements the kernel relay channel API for efficient kernel-to-userspace data streaming through per-CPU or global ring buffers exposed as files. It handles buffer allocation, sub-buffer switching, CPU hotplug buffer creation, mmap/read/poll file operations, and channel lifecycle management.

## Important APIs/Data Structures
- Global `relay_channels` protected by `relay_channels_mutex` tracks open channels for CPU hotplug.
- `struct rchan` represents a channel with per-CPU `struct rchan_buf *` pointers, sub-buffer geometry, callbacks, parent dentry, and private data.
- `struct rchan_buf` tracks mapped buffer memory, page array, padding per sub-buffer, produced/consumed counters, read waitqueue, wakeup irq-work, dentry, CPU, offset, stats, and kref.
- Public APIs include `relay_open()`, `relay_close()`, `relay_reset()`, `relay_flush()`, `relay_switch_subbuf()`, `relay_subbufs_consumed()`, `relay_prepare_cpu()`, `relay_buf_full()`, `relay_stats()`, and exported `relay_file_operations`.
- Filesystem callbacks supplied by clients are `create_buf_file`, `remove_buf_file`, and optional `subbuf_start`.

## Control Flow
`relay_open()` validates geometry and callbacks, allocates the `rchan` and per-CPU pointer area, initializes channel fields, then under `relay_channels_mutex` opens buffers for each online CPU and links the channel onto `relay_channels`. `relay_open_buf()` either reuses the global buffer or creates a new `rchan_buf`, allocates pages, maps them with `vmap()`, creates the relay file through client callbacks, initializes counters with `__relay_reset()`, and publishes the per-CPU pointer.

Writers use `relay_switch_subbuf()` when an event does not fit or when flushing. It finalizes the previous sub-buffer, records padding, updates file size or early byte count, wakes readers through irq-work, moves to the next sub-buffer, invokes `subbuf_start`, and returns zero if the buffer is full or the event is larger than the sub-buffer.

Readers open relay files through `relay_file_open()`, poll via `relay_file_poll()`, mmap through `relay_file_mmap_prepare()` and `relay_buf_fault()`, or read via `relay_file_read()`. The read path serializes with the inode lock, finds the first non-padding byte, copies available bytes to userspace, advances consumed byte/sub-buffer counters, and updates the file position within the ring.

`relay_close()` marks buffers finalized, syncs pending wakeup irq-work, calls the client remove callback, drops krefs, removes the channel from the hotplug list, and frees channel storage when the final buffer reference is gone. `relay_prepare_cpu()` creates missing buffers for newly prepared CPUs.

## Dependencies
- Memory management: page allocation, `vmap()`/`vunmap()`, `vmalloc_to_page()`, mmap fault handling, and VMA flags.
- VFS/debugfs-style file integration through dentries, inodes, file operations, poll, mmap prepare, and user copies.
- CPU hotplug and per-CPU allocation APIs.
- Waitqueues, irq-work, krefs, mutexes, string allocation, and relay client callbacks from `linux/relay.h`.

## Integration Points
- Kernel tracing and instrumentation clients open relay channels and implement file creation/removal callbacks in their chosen filesystem.
- Userspace consumes data through relay files using read, poll, or mmap.
- CPU hotplug calls `relay_prepare_cpu()` so active channels gain buffers for newly online/prepared CPUs.
- Client write paths call `relay_switch_subbuf()` and `relay_subbufs_consumed()` according to overwrite or producer/consumer mode.

## Risks
- Ring accounting around `subbufs_produced`, `subbufs_consumed`, `bytes_consumed`, padding, and wraparound is easy to corrupt, causing lost data or stale reads.
- `relay_switch_subbuf()` relies on memory barriers before waking readers so userspace sees completed sub-buffers.
- Waking readers directly from scheduler-sensitive contexts can deadlock, so irq-work deferral must remain intact.
- Channel close races with open file references are managed by krefs; missing reference drops would leak buffers or free mapped memory too early.
- Global-channel handling reuses CPU 0 storage and must not create duplicate buffers.
- Buffer size validation prevents multiplication overflow, but clients can still choose large allocations that fail under memory pressure.

## Test/Build Signals
- Build tests should cover relay clients and exported `relay_file_operations`.
- Runtime tests should cover read, poll, mmap faulting, flush, reset, close with open file descriptors, and CPU hotplug buffer creation.
- Stress tests should write events that exactly fill sub-buffers, exceed sub-buffer size, wrap the ring, and include padding.
- Memory fault injection should exercise page allocation, `vmap()`, channel allocation, and file creation failures with cleanup.
- Reader wakeup tests should verify poll/read visibility after `relay_switch_subbuf()` and no wakeups after finalization except error state.
