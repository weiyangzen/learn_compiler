# Research: sources/linux/drivers/nvme/host/tcp.c

## Purpose
This file implements the Linux NVMe over Fabrics TCP host transport. It binds the generic NVMe fabrics controller model and blk-mq request queues to kernel TCP sockets, optional TLS PSK handshakes, NVMe/TCP capsule negotiation, PDU send/receive state machines, reconnect/error recovery, queue teardown, and transport registration under the `tcp` fabrics transport name.

## Important APIs/data structures
The main state containers are `struct nvme_tcp_ctrl`, which embeds `struct nvme_ctrl`, admin and I/O tag sets, socket addresses, work items, async event request state, and queue distribution counts, and `struct nvme_tcp_queue`, which owns one TCP socket, send/receive state, digest flags, TLS state, work item, and pending request lists. `struct nvme_tcp_request` extends per-request blk-mq private data with command/data PDU buffers, iterators, digests, R2T/H2C counters, and send state.

Key callbacks exported to the NVMe core are collected in `nvme_tcp_ctrl_ops` and `nvme_tcp_mq_ops`/`nvme_tcp_admin_mq_ops`. Transport creation is exposed through `struct nvmf_transport_ops nvme_tcp_transport`. Module parameters tune socket priority, workqueue binding, and TLS handshake timeout.

## Control flow
Module init validates NVMe/TCP structure sizes, creates `nvme_tcp_wq`, initializes per-CPU queue counters, and registers the fabrics transport. Controller creation parses target and optional source addresses, rejects duplicate connections unless allowed, allocates queues, initializes `nvme_ctrl`, adds the controller, transitions to connecting, and calls `nvme_tcp_setup_ctrl()`.

Admin setup allocates a socket-backed queue, optionally performs TLS, sends an ICReq/receives ICResp, allocates an admin tag set, starts the queue, enables the controller, and finishes NVMe initialization. I/O setup negotiates queue count, allocates queues and tag sets, starts queues, and handles reconnect-time queue-count changes under freeze/unfreeze.

Request submission builds a command PDU through `nvme_tcp_setup_cmd_pdu()`, maps the SGL as null, inline data, or transport data, starts the blk request, and queues it to the lockless pending list. `nvme_tcp_io_work()` repeatedly drains send state with `nvme_tcp_try_send()` and receive state with `nvme_tcp_try_recv()` for a bounded time slice. The send path walks command PDU, H2C data PDU, payload, and data digest states. The receive path parses response/data/R2T/termination PDUs, verifies header and data digests, copies C2H data into request iterators, completes CQEs, or schedules H2C data after R2T.

Socket callbacks schedule work on read readiness, write-space availability, and connection state changes. Errors move the controller to reset/reconnect flow, teardown queues, revoke generated TLS keys when secure concatenation requires it, and either reconnect or delete according to fabrics reconnect policy.

## Dependencies
This file depends on kernel networking (`sock`, `tcp`, callbacks, busy poll), TLS handshake/keyring helpers when `CONFIG_NVME_TCP_TLS` is enabled, crc32c for NVMe/TCP digests, blk-mq, NVMe core and fabrics helpers from `nvme.h` and `fabrics.h`, and workqueues from the NVMe core (`nvme_wq`, `nvme_reset_wq`, `nvme_delete_wq`). It also uses tracepoint support for socket data-ready tracing.

## Integration points
It registers the `tcp` NVMe fabrics transport and supplies controller operations used by the NVMe core for register access, async events, deletion, reset, address reporting, and virtual boundary constraints. It integrates with blk-mq through request allocation, queue mapping, timeout, completion, and polling callbacks. It consumes fabrics options such as target address, source address, host interface, digests, TLS, keyring, and queue counts. It also participates in NVMe authentication/TLS secure concatenation by using negotiated PSKs and revoking generated keys during recovery.

## Risks
The highest-risk areas are concurrency around socket callbacks, queue teardown, request completion racing with send iterators, and controller state transitions during reset/delete/reconnect. Digest handling must match NVMe/TCP flags exactly or valid traffic can be rejected, while failure to reject malformed PDUs can corrupt request state. TLS secure concatenation has a two-phase admin queue setup with key lifetime constraints. OTP-like resource pressure risks exist in reclaim paths, so the code explicitly uses `memalloc_noreclaim`/`memalloc_noio` around send and socket release.

## Test/build signals
Build coverage requires the NVMe host, fabrics, TCP transport, blk-mq, and networking stack, with additional TLS coverage under `CONFIG_NVME_TCP_TLS`. Compile-time `BUILD_BUG_ON()` checks assert wire-structure sizes. Runtime signals include successful fabrics `connect` with `transport=tcp`, sysfs/module parameter behavior, queue creation logs, digest mismatch errors, timeout/error recovery paths, reconnect attempts, polling completions, and TLS handshake success/failure logs.
