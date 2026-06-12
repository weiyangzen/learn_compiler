# Research: sources/linux/net/ceph/messenger.c

## Purpose

This file is the shared Ceph messenger core.  It owns connection lifetime, socket callbacks, workqueue scheduling, fault/backoff handling, message queueing and revocation, data-cursor traversal, address parsing, message allocation/refcounting, and protocol-independent dispatch between msgr1 and msgr2 implementations.

## Important APIs/Data Structures

- Module-level lifecycle: `ceph_msgr_init()`, `ceph_msgr_exit()`, `ceph_msgr_flush()`, slab cache `ceph_msg_cache`, workqueue `ceph_msgr_wq`, and shared `ceph_zero_page`.
- Connection lifecycle: `ceph_con_init()`, `ceph_con_open()`, `ceph_con_close()`, `ceph_con_reset_session()`, `ceph_con_close_socket()`, `ceph_con_opened()`, and `ceph_tcp_connect()`.
- Work and socket state: `ceph_con_workfn()`, `queue_con()`, `cancel_con()`, `con_fault()`, socket callbacks, `sock_state` transition helpers, and connection flags guarded by `ceph_con_flag_*()`.
- Message flow: `ceph_con_send()`, `ceph_con_get_out_msg()`, `ceph_con_process_message()`, `ceph_msg_revoke()`, `ceph_msg_revoke_incoming()`, `ceph_con_discard_sent()`, and `ceph_con_discard_requeued()`.
- Data handling: `struct ceph_msg_data_cursor` helpers for pages, pagelists, block bios, bvecs, and iov_iters; `ceph_msg_data_cursor_init()`, `ceph_msg_data_next()`, and `ceph_msg_data_advance()`.
- Message memory: `ceph_msg_new2()`, `ceph_msg_new()`, `ceph_con_in_msg_alloc()`, `ceph_msg_get()`, `ceph_msg_put()`, and `ceph_msg_dump()`.
- Address helpers: `ceph_pr_addr()`, `ceph_addr_is_blank()`, `ceph_addr_port()`, `ceph_addr_set_port()`, and `ceph_parse_ips()`.

## Control Flow

Initialization creates a message slab cache, pins the global zero page, and allocates a reclaim-aware per-CPU workqueue.  Each connection is initialized in `CLOSED` state with queues, mutex, and delayed work.  `ceph_con_open()` sets the peer entity/address, moves to `PREOPEN`, and queues work.  The worker calls either `ceph_con_v1_try_read()/try_write()` or `ceph_con_v2_try_read()/try_write()` depending on messenger mode.

Socket callbacks do minimal work: they update socket state/flags and queue the connection.  The worker holds `con->mutex`, handles pending socket-close and backoff flags, skips closed/standby connections, attempts protocol reads then writes, and invokes `con_fault()` on non-retry errors.  Fault handling closes protocol state, requeues sent-but-unacked messages, marks lossy connections closed, otherwise either enters standby when nothing is pending or schedules reconnect with exponential delay.

Outgoing messages are queued by `ceph_con_send()`, which stamps the source, assigns the connection reference, appends to `out_queue`, clears standby if needed, and sets `WRITE_PENDING`.  Protocol code pulls messages with `ceph_con_get_out_msg()`, assigning monotonically increasing message sequence numbers only on first send and moving messages to `out_sent` until ACKed.  Incoming messages are allocated with the connection's `alloc_msg` callback, dispatched with `ops->dispatch()` outside the mutex, then processing resumes under the mutex.

Data cursors abstract the message data backing store.  Protocol implementations repeatedly ask for the next page/offset/length and advance by bytes actually transferred, while the cursor moves across multiple data items and tracks CRC boundaries.

## Dependencies

This file depends on Linux networking sockets/TCP, workqueues, krefs, slab/kvmalloc, highmem page mapping, DNS resolver support when enabled, block-layer bio support when enabled, Ceph feature/options definitions, pagelist and buffer helpers, and the version-specific messenger entry points in `messenger_v1.c` and `messenger_v2.c`.

## Integration Points

The monitor client and OSD client embed `struct ceph_connection` and provide `struct ceph_connection_operations` callbacks for reference management, allocation, dispatch, auth, and fault handling.  The version-specific files implement protocol handshakes and frame/message I/O but rely on this file for sockets, queues, refcounts, common message allocation, ACK discard, keepalive scheduling, and data traversal.  Address parsing feeds initial monitor maps and messenger bind/identity state.  Message pools in `msgpool.c` reuse `ceph_msg_new2()` and return messages through `ceph_msg_put()`.

## Risks

Concurrency is the central risk: socket callbacks can run asynchronously with the worker and connection teardown, so flags and socket state transitions must stay consistent.  The worker drops `con->mutex` during dispatch and allocation callbacks, so code must recheck connection state after callbacks.  Fault handling requeues sent messages; incorrect ACK or sequence handling can duplicate operations or drop replies.  Data cursors rely on `BUG_ON()` invariants around lengths and page boundaries, making malformed internal state fatal.  DNS resolution is optional and parsing accepts hostnames only when configured.  `ceph_msg_data_iter_next()` assumes pages are pinned by upper layers and temporarily drops the page reference it obtains, so callers must honor that ownership contract.

## Test/Build Signals

Build signals include `CONFIG_BLOCK`, DNS resolver configuration, and both msgr1/msgr2 compilation paths.  Runtime signals include successful connect/reconnect cycles, ACK-driven removal from `out_sent`, keepalive timeout behavior, monitor/OSD message dispatch, revocation during active send/receive, and clean `ceph_msgr_flush()` during teardown.  Focused stress testing should exercise disconnects during writes, duplicate/old incoming sequences, large multi-item data payloads, RX bounce mode, sparse reads, DNS and literal monitor address parsing, and low-memory paths in message allocation.
