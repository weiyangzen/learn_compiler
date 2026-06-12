# Research: sources/linux/include/linux/ceph/messenger.h

## Purpose
Defines the in-kernel Ceph messenger interface: connection callbacks, message buffers and cursors, data payload representations, v1/v2 connection state, socket lifecycle functions, and message allocation/reference APIs.

## Important APIs/Data Structures
- `struct ceph_connection_operations` is the callback table for dispatch, auth, allocation, signing, sparse reads, and fault handling.
- `struct ceph_messenger` owns local identity, encoded address, network namespace, and global sequence state.
- `struct ceph_msg`, `ceph_msg_data`, and `ceph_msg_data_cursor` represent message front/middle/data payloads and iteration state.
- `struct ceph_connection` tracks peer identity, socket state, queues, seq/ack state, work item, and v1/v2 protocol-specific state.
- APIs cover connection init/open/close/send, keepalives, data attachment, message allocation, refs, and protocol-specific read/write paths.

## Control Flow
Clients initialize a messenger and connection, open a peer address, queue messages with `ceph_con_send()`, and worker code advances v1/v2 state machines through banners, auth/session setup, reads, writes, acks, keepalives, and faults. Data cursors walk pages, pagelists, bvecs, bios, or iterators for transfer and CRC.

## Dependencies
Depends on crypto, networking, workqueue, bvec/uio, radix-tree, and Ceph `types.h` plus `buffer.h`. Block bio support is conditional on `CONFIG_BLOCK`.

## Integration Points
Monitor and OSD clients embed `ceph_connection`, allocate `ceph_msg`, and implement operation callbacks. `msgr.h` supplies packed wire headers consumed by this runtime layer.

## Risks
Concurrency is high: mutexes, atomics, workqueues, socket callbacks, and refcounts must align. Payload cursor length mistakes can corrupt CRCs or data placement. v1/v2 mode differences, auth callbacks, and encryption buffers are compatibility-sensitive.

## Test/Build Signals
Build signals include missing crypto/net/block dependencies. Runtime signals include connection state transitions, reconnect ordering, ack discard behavior, keepalive expiry, sparse-read completion, CRC/signature failures, and leak-free message refs.
