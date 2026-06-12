# Research: sources/linux/drivers/hv/channel.c

## Purpose
This file implements core VMBus channel operations for Hyper-V guests: event notification, ring allocation/freeing, GPADL creation/teardown, channel open/close, target CPU modification, packet send/receive wrappers, and request ID tracking.

## Important APIs/Data Structures
- GPADL helpers `hv_gpadl_size()`, `hv_ring_gpadl_send_hvpgoffset()`, `hv_gpadl_hvpfn()`, `create_gpadl_header()`, `__vmbus_establish_gpadl()`, `vmbus_establish_gpadl()`, and `vmbus_teardown_gpadl()` describe guest memory to Hyper-V.
- Ring APIs `vmbus_alloc_ring()`, `vmbus_free_ring()`, `vmbus_open()`, `vmbus_connect_ring()`, `vmbus_disconnect_ring()`, and `vmbus_close()` manage channel ring buffers and open state.
- Packet APIs `vmbus_sendpacket_getid()`, `vmbus_sendpacket()`, `vmbus_sendpacket_mpb_desc()`, `vmbus_recvpacket()`, and `vmbus_recvpacket_raw()` wrap ring-buffer read/write with VMBus packet descriptors.
- Requestor helpers `vmbus_next_request_id()`, `__vmbus_request_addr_match()`, `vmbus_request_addr_match()`, and `vmbus_request_addr()` allocate transaction IDs and match completions back to guest addresses.
- Channel control APIs include `vmbus_setevent()`, `vmbus_send_tl_connect_request()`, and `vmbus_send_modifychannel()`.

## Control Flow
- Opening a channel first allocates ring pages if needed, initializes the requestor array, establishes a ring GPADL, initializes outbound/inbound ring buffers, posts `CHANNELMSG_OPENCHANNEL`, waits for completion, and transitions to `CHANNEL_OPENED_STATE`.
- GPADL establishment builds a header and optional body messages containing Hyper-V PFNs, optionally decrypts memory for host visibility, posts header/body messages, waits for `GPADL_CREATED`, and records the handle on success.
- Closing disables callbacks/tasklet access, posts `CHANNELMSG_CLOSECHANNEL`, tears down the ring GPADL, re-encrypts memory when needed, frees requestor state, and frees ring pages if the disconnect path succeeds.
- Modify-channel requests choose an ACK or no-ACK path based on negotiated VMBus protocol version; the ACK path temporarily releases `channel_mutex` while waiting for the host response.
- Packet send paths build aligned VMBus descriptors and call `hv_ringbuffer_write()`; receive paths delegate to `hv_ringbuffer_read()` with raw/non-raw mode.
- Request IDs are allocated from a lock-protected free-list encoded inside `req_arr`; completion matching returns the stored address and returns the ID slot to the free list.

## Dependencies
- Includes `linux/hyperv.h`, architecture Hyper-V helpers from `asm/mshyperv.h`, and local `hyperv_vmbus.h`.
- Depends on global `vmbus_connection` state, VMBus message posting, channel message completion handling, ring buffer helpers, tasklets, completions, spinlocks, mutexes, page allocation, memory encryption/decryption APIs, and tracing hooks.
- Uses negotiated protocol version constants to choose modify-channel semantics.

## Integration Points
- Exported VMBus channel APIs are used by Hyper-V client drivers for device communication.
- Works with `channel_mgmt.c` for offers/rescinds and completion signaling, `connection.c` for message posting, and `ring_buffer.c` for actual ring I/O.
- Cooperates with confidential-computing visibility flags (`co_external_memory`, `co_ring_buffer`) when deciding whether to decrypt GPADL memory for the host.
- Uses monitor pages or direct event signaling in `vmbus_setevent()` depending on offer state and low-latency mode.

## Risks
- GPADL memory encryption state is deliberately conservative: if decryption/encryption state is unknown, memory can be leaked instead of returned to the allocator.
- Channel rescind races are checked before/after host messages, but any new wait path must keep rescind completion and `channel_mutex` ordering in mind.
- `vmbus_reset_channel_cb()` prevents callback/ring races by disabling the tasklet and clearing callback pointers; client drivers must still quiesce deferred work such as NAPI before closing.
- Requestor IDs reserve transaction ID 0 and use `trans_id - 1` as an array index; off-by-one changes would break completion matching.
- Ring GPADL size and send-offset calculations differ between guest `PAGE_SIZE` and Hyper-V page size; this is especially sensitive on guests where those sizes diverge.

## Test/Build Signals
- Built as part of `hv_vmbus` when `CONFIG_HYPERV_VMBUS` is enabled.
- Runtime signals include successful `CHANNELMSG_OPENCHANNEL`/`GPADL_CREATED` completions, packet send/receive through ring buffers, target CPU modification success or `-EAGAIN`, and clean close/GPADL teardown without memory-visibility warnings.
- Tracepoints such as `trace_vmbus_open`, `trace_vmbus_establish_gpadl_header/body`, `trace_vmbus_teardown_gpadl`, and send/modify traces provide observability.
