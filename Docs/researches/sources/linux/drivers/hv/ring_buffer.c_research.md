# Research: sources/linux/drivers/hv/ring_buffer.c

## Purpose

`ring_buffer.c` implements the Hyper-V VMBus ring buffer primitives used by channel drivers to exchange packets with the host. It handles ring initialization and cleanup, write-side packet insertion and host signaling, read-side packet iteration, debug accounting, and careful memory ordering around shared guest/host memory.

## Important APIs and Data Structures

- `struct hv_ring_buffer_info` is the central state holder. This file uses its mapped `ring_buffer`, `ring_datasize`, `ring_size`, `priv_read_index`, `pkt_buffer`, `ring_lock`, and `ring_buffer_mutex` fields.
- `struct hv_ring_buffer` is the shared page-format header and data area. It carries `read_index`, `write_index`, `interrupt_mask`, `feature_bits`, and `pending_send_sz`.
- `struct vmbus_channel` supplies inbound/outbound ring buffers, callback/request-id hooks, rescind state, and debug counters such as `intr_out_empty`, `intr_in_full`, `out_full_first`, and `out_full_total`.
- Exported APIs include `hv_ringbuffer_get_debuginfo()`, `hv_ringbuffer_pre_init()`, `hv_ringbuffer_init()`, `hv_ringbuffer_cleanup()`, `hv_ringbuffer_spinlock_busy()`, `hv_ringbuffer_write()`, `hv_ringbuffer_read()`, `hv_pkt_iter_first()`, `__hv_pkt_iter_next()`, and `hv_pkt_iter_close()`.
- Packet handling is based on `struct vmpacket_descriptor`; `len8`, `offset8`, flags, and `trans_id` determine packet boundaries and request correlation.

## Control Flow

Initialization begins with `hv_ringbuffer_pre_init()` setting up mutexes on a channel's inbound and outbound ring buffers. `hv_ringbuffer_init()` double maps ring pages with `vmap()` so wraparound packet data can be copied linearly, zeros the header page, sets read and write indices to zero, enables flow-control feature bits, computes sizes, initializes `priv_read_index`, optionally allocates a packet copy buffer, and initializes the spinlock. `hv_ringbuffer_cleanup()` unmaps the ring and releases the packet copy buffer.

Write flow is implemented by `hv_ringbuffer_write()`. It rejects rescinded channels, sums the kvec payload plus trailer, takes the outbound ring spinlock, checks free space, copies all packet fragments into the double-mapped ring, optionally allocates a request ID for completion-tracked packets, writes the transaction ID with `WRITE_ONCE()`, appends previous-index trailer data, issues a full memory barrier, publishes the new write index, releases the lock, and calls `hv_signal_on_write()` if the ring transitioned from empty to non-empty. If a channel is rescinded after publication, it reclaims request IDs when possible and reports `-ENODEV`.

Read flow uses a private iterator. `hv_pkt_iter_first()` calculates bytes available using `priv_read_index` and an acquire load of the host-written `write_index`, validates/caps packet length and offset from shared memory, copies the packet into `pkt_buffer`, and normalizes descriptor length/offset in the copy. `__hv_pkt_iter_next()` advances `priv_read_index` by packet length plus the VMBus packet trailer and returns the next copied packet. `hv_pkt_iter_close()` publishes the new `read_index` and decides whether to signal the host if pending-send flow control indicates the host was blocked by a full inbound ring.

The convenience `hv_ringbuffer_read()` wraps the iterator for callers that want one packet copied into a caller buffer. It returns zero with `buffer_actual_len == 0` if no descriptor is available, `-ENOBUFS` if the caller buffer is too small, and otherwise advances and closes the iterator.

## Dependencies

The file depends on Linux memory management, `vmap()`/`vunmap()`, scatter/gather `kvec`, reciprocal arithmetic, spinlocks, mutexes, prefetch/memory-ordering primitives, and Hyper-V architecture helpers from `asm/mshyperv.h`. It uses shared VMBus definitions from `linux/hyperv.h` and `hyperv_vmbus.h`, including channel structures, ring structures, event signaling, debug-delay hooks, and request-id callbacks.

## Integration Points

- VMBus channel open/setup code supplies pages to `hv_ringbuffer_init()` and later calls cleanup when the channel closes.
- VMBus client drivers send packets through `hv_ringbuffer_write()` and consume packets through `hv_ringbuffer_read()` or the iterator exports.
- `vmbus_drv.c` sysfs debug attributes call `hv_ringbuffer_get_debuginfo()` and channel-level helpers call `hv_get_bytes_to_read()`/`hv_get_bytes_to_write()` from the shared ring API.
- Host notification is integrated through `vmbus_setevent()`, called only after transition checks to avoid excessive or invalid signaling.
- Panic-sensitive users, such as framebuffer panic paths, can query `hv_ringbuffer_spinlock_busy()` before attempting atomic-context operations.

## Risks

- Shared-memory packet descriptors can be modified by the host at any time. The file mitigates this by copying packet data and normalizing descriptor fields, but any new direct use of shared descriptor fields would be risky.
- Memory barriers are essential. `virt_mb()`, `virt_rmb()`, acquire loads, and `WRITE_ONCE()` protect ring publication and consumption ordering; changing them can create missed packets, stale reads, or host/guest races.
- The ring intentionally leaves at least one byte free to distinguish full from empty. Misinterpreting `hv_get_bytes_to_write()` can break this invariant.
- `hv_ringbuffer_init()` can leak the `vmap()` mapping if packet-buffer allocation fails after a successful map, because the function returns `-ENOMEM` without unmapping in that branch.
- Host signaling is deliberately conservative. Signaling in the wrong cases can harm performance or trigger host throttling behavior described in the file comments.
- Request ID allocation happens after packet data is copied but before write-index publication; error handling has to preserve ID lifetime semantics with completion paths and rescind races.

## Test and Build Signals

- Build coverage requires Hyper-V VMBus structures, `vmap()`, exported symbol support, and architecture memory-ordering helpers.
- Unit-level validation would focus on ring initialization sizes, wraparound copy behavior, full-ring detection, packet iteration across ring boundaries, and iterator close signaling thresholds.
- Runtime signals include correct VMBus channel traffic, no unexpected `-EAGAIN` under normal load, stable request/completion correlation, and sane sysfs debug counters for read/write indices and available bytes.
- Stress cases should include rescind during write, full inbound rings with `pending_send_sz`, large packets capped by `pkt_buffer_size`, and malicious or corrupted descriptor lengths/offsets.
