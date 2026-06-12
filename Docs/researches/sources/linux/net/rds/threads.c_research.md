# Research: sources/linux/net/rds/threads.c

## Purpose
This file owns the RDS worker model for connection management, send retry, receive retry, shutdown, and reconnect backoff. It also provides IPv6 address ordering used to avoid dueling TCP reconnects.

## Important APIs and Data Structures
- `struct workqueue_struct *rds_wq` is the shared ordered RDS workqueue.
- `rds_connect_path_complete()` and `rds_connect_complete()` mark paths up and schedule send/receive work.
- `rds_queue_reconnect()` implements randomized exponential reconnect backoff.
- `rds_connect_worker()`, `rds_send_worker()`, `rds_recv_worker()`, and `rds_shutdown_worker()` are delayed-work callbacks attached to connection paths.
- `rds_threads_init()` and `rds_threads_exit()` create and destroy `krdsd`.
- `rds_addr_cmp()` compares IPv6 addresses in network order.

## Control Flow
When a transport completes connection setup, `rds_connect_path_complete()` transitions the path to `RDS_CONN_UP`, resets backoff, queues a congestion map update, schedules send and receive workers, and resets the proposed protocol version. Failed state transition drops the path.

Reconnect scheduling sets `RDS_RECONNECT_PENDING`, optionally queues an immediate first reconnect, then applies random delay modulo the current backoff and doubles the ceiling up to the sysctl max. For TCP, only the smaller address initiates reconnects to avoid duels. `rds_connect_worker()` clears the pending bit, transitions DOWN to CONNECTING, calls transport `conn_path_connect`, and either leaves progress to callbacks or requeues/drops on failure. Send and receive workers call `rds_send_xmit()` and transport `recv_path()` respectively, mapping `-EAGAIN` to immediate retry and `-ENOMEM` to delayed retry.

## Dependencies
The file depends on Linux workqueues, random bytes, RDS connection state helpers, sysctl reconnect globals, transport callbacks, send logic in `send.c`, and stats counters.

## Integration Points
Every RDS connection path uses these workers for asynchronous lifecycle management. TCP connect/listen code relies on `rds_addr_cmp()` for address-order policy. Transport implementations provide the connect, receive, and shutdown callbacks called by these workers.

## Risks
State-machine transitions must match the documented lifecycle. Incorrect reconnect backoff or address ordering can produce reconnect storms or stalled TCP reconnects. Workers check `rds_destroy_pending()` before queueing more work, but races with teardown remain important. The single-threaded workqueue simplifies ordering but may become a bottleneck under many busy connections.

## Test and Build Signals
Runtime signals include creation of `krdsd`, successful DOWN-to-CONNECTING-to-UP transitions, randomized reconnect delays after failures, stats increments for immediate and delayed retries, and orderly shutdown worker execution. TCP tests should confirm only the smaller address initiates reconnect.
