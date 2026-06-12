# Research: sources/linux/drivers/block/drbd/drbd_worker.c

## Purpose
`drbd_worker.c` implements the DRBD worker-side execution engine for deferred I/O completion handling, resync and online-verify traffic, replication message sending, metadata flush work, and general per-connection workqueue draining. It is the file where state-machine decisions become actual disk, network, and timer-driven activity.

## Important APIs/Data Structures
- End-I/O handlers:
  - `drbd_md_endio()`
  - `drbd_peer_request_endio()`
  - `drbd_request_endio()`
  - helpers `drbd_endio_read_sec_final()` and `drbd_endio_write_sec_final()`
- Checksum helpers:
  - `drbd_csum_ee()`
  - `drbd_csum_bio()`
  - `w_e_send_csum()`
- Resync/verify scheduling:
  - `w_resync_timer()`, `resync_timer_fn()`
  - `make_resync_request()`, `make_ov_request()`
  - `drbd_rs_controller()`, `drbd_rs_number_requests()`, `drbd_rs_controller_reset()`
  - `drbd_start_resync()`, `drbd_resync_finished()`
- Worker callbacks for wire replies/sends:
  - `w_e_end_data_req()`, `w_e_end_rsdata_req()`, `w_e_end_csum_rs_req()`
  - `w_e_end_ov_req()`, `w_e_end_ov_reply()`
  - `w_send_dblock()`, `w_send_read_req()`, `w_send_out_of_sync()`, `w_send_write_hint()`
- Deferred device work:
  - `do_device_work()`, `do_unqueued_work()`, `get_work_bits()`
  - device actions like `go_diskless()`, `drbd_ldev_destroy()`, `update_on_disk_bitmap()`
- Worker loop:
  - `wait_for_work()`
  - `drbd_worker()`
- Control structures:
  - `struct fifo_buffer` usage for resync rate planning
  - `struct drbd_work`, `struct drbd_peer_request`, `struct drbd_request`, `struct drbd_device_work`

## Control Flow
- Completion path:
  - Local and peer bios finish in IRQ or softirq context, mark error state, update counters, and either queue follow-up worker items or directly complete master bios.
- Resync/verify production path:
  - Timer callbacks queue `w_resync_timer`, which dispatches either `make_resync_request()` or `make_ov_request()` based on `device->state.conn`.
  - `make_resync_request()` walks the dirty bitmap, coalesces adjacent blocks when possible, gates on socket backpressure and local-disk availability, then sends checksum requests or raw resync requests.
  - `make_ov_request()` walks verification sectors sequentially and sends `P_OV_REQUEST`s until rate or stop-sector limits are hit.
- Resync completion path:
  - Reply worker callbacks update in-sync/out-of-sync state, free requests early to avoid congestion deadlocks, and eventually drive `drbd_resync_finished()`.
  - `drbd_resync_finished()` finalizes state, updates UUIDs and bitmap state, emits stats, may invoke helper scripts, and pushes the connection back to `C_CONNECTED`.
- Replication send path:
  - `w_send_dblock()` and `w_send_read_req()` serialize network sends with epoch barriers via `maybe_send_barrier()` and optional remote unplug hints.
- Main worker loop:
  - `drbd_worker()` waits for queued work or flag-based device work, executes callbacks, converts callback failure into `C_NETWORK_FAILURE` when appropriate, and drains remaining work with cancel semantics on shutdown.

## Dependencies
- Includes Linux block, bio, crypto, memory-management, timer, socket, and module headers.
- Includes DRBD internals through `drbd_int.h`, `drbd_protocol.h`, and `drbd_req.h`.
- Depends on many external DRBD helpers: request state transitions, bitmap operations, metadata sync, UUID manipulation, packet send helpers, thread control, and event broadcasting.
- Uses RCU, spinlocks, mutexes, atomics, wait queues, timers, and krefs extensively.

## Integration Points
- Consumes state transitions initiated in `drbd_state.c`; for example, entering sync or verify states causes timer work and later completion logic in this file.
- Feeds back into the state machine through `_drbd_set_state()` and `conn_request_state()` when resync completes, network send callbacks fail, or disk detach progression is required.
- Uses checksum and verify transforms from connection configuration and emits protocol packets such as `P_DATA_REPLY`, `P_RS_DATA_REPLY`, `P_OV_REPLY`, `P_BARRIER`, and various ACKs.
- Updates user-visible progress through `drbd_bcast_event()`, metadata writes, log messages, and helper invocations such as `before-resync-*`, `after-resync-target`, `out-of-sync`, and `unfence-peer`.

## Risks
- The file spans multiple execution contexts: IRQ completion, timer callbacks, worker-thread context, and lock-held paths. Context mistakes here are high impact.
- Many paths intentionally free requests before network send completion to avoid distributed deadlocks; lifetime assumptions are therefore subtle.
- Resync throttling combines socket backpressure, bitmap iteration, disk queue limits, and configurable planning; a bug can degrade throughput or livelock progress.
- Delayed completion of aborted local requests is treated as potential memory corruption and can trigger a panic, which reflects how dangerous local abort semantics are.
- Shutdown handling depends on callbacks honoring the `cancel` flag; a callback that ignores it can race teardown.

## Test/Build Signals
- The file contains strong runtime diagnostics: warnings for backoff, resync postponement, checksum/send failures, unexpected signals, and explicit stats when resync or verify completes.
- Fatal invariants exist through `panic`, `BUG`, and `D_ASSERT`, especially around aborted requests, digest sizes, and shutdown expectations.
- Timers, counters, and state transitions expose observable progress signals: `rs_total`, `ov_left`, `rs_pending_cnt`, metadata sync calls, and event broadcasts.
- Build success is a significant integration signal because this file touches a very wide cross-section of DRBD and Linux block-layer APIs.
