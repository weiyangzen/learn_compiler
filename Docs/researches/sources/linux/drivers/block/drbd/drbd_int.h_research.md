# Research: sources/linux/drivers/block/drbd/drbd_int.h

## Purpose
This header is DRBD's central internal contract. It defines the core runtime objects, counters, flags, geometry constants, helper inlines, and cross-file function declarations that bind request processing, replication transport, metadata handling, bitmap management, and resource/device/connection lifecycle into one subsystem.

## Important APIs/Data Structures
- Global configuration and shared state:
  - Module parameters exposed as `extern`: `drbd_minor_count`, `drbd_usermode_helper`, `drbd_proc_details`, and fault-injection controls.
  - Global registries: `drbd_devices`, `drbd_resources`, `drbd_ratelimit_state`, `resources_mutex`.
- Request and work model:
  - `struct drbd_work` and `struct drbd_device_work`: generic queued callback units.
  - `struct drbd_request`: local I/O tracking object with `private_bio`, embedded `struct drbd_interval i`, epoch number, transfer-log linkage, per-phase timestamps, completion refs, and `rq_state`.
  - `struct drbd_peer_request`: peer-originated or resync I/O object with interval, page list, per-request flags, pending bio count, and either block ID or digest pointer.
  - `struct drbd_epoch`: groups requests behind write barriers and tracks outstanding request count per epoch.
- Concurrency and threads:
  - `enum drbd_thread_state`, `struct drbd_thread`, and helpers `get_t_state()`, `drbd_thread_stop*()`, `drbd_thread_restart_nowait()`.
  - `struct drbd_work_queue`: lock-protected list plus wait queue for sender/worker processing.
- Replication topology:
  - `struct drbd_resource`: top-level administrative unit holding devices, connections, configuration mutexes, request lock, and CPU affinity mask.
  - `struct drbd_connection`: socket pair, transport state, transfer log, crypto transforms, receiver/worker threads, sender queue, and epoch tracking.
  - `struct drbd_peer_device`: per-volume view of a device across one connection.
  - `struct drbd_device`: volume-level object containing block device state, timers, bitmap, activity log, request interval trees, resync state, metadata I/O state, and deferred submitter queue.
- Metadata and bitmap support:
  - `struct drbd_md`, `struct drbd_backing_dev`, `struct drbd_md_io`, `struct bm_io_work`, `struct bm_extent`, `struct bm_xfer_ctx`, and bitmap geometry macros such as `BM_SECT_TO_BIT`, `BM_EXT_TO_SECT`, `DRBD_MAX_BIO_SIZE`, and `DRBD_MAX_SECTORS_FLEX`.
- Selected inline helpers with operational impact:
  - `drbd_insert_fault()`, `drbd_submit_bio_noacct()`
  - workqueue helpers `drbd_queue_work()`, `drbd_queue_work_if_unqueued()`, `drbd_device_post_work()`
  - lifecycle/reference helpers `get_ldev_if_state()`, `get_ldev()`, `put_ldev()`
  - counters such as `inc_ap_pending()`, `dec_ap_pending()`, `inc_rs_pending()`, `inc_unacked()`
  - state gates such as `drbd_state_is_stable()`, `drbd_suspended()`, `may_inc_ap_bio()`, `inc_ap_bio()`, `dec_ap_bio()`
  - metadata geometry helpers `drbd_md_first_sector()`, `drbd_md_last_sector()`, `drbd_md_ss()`, `drbd_get_max_capacity()`

## Control Flow
The header itself is declarative, but it exposes the subsystem's intended runtime flow:
1. Resources own connections; resources and devices are tracked globally through `drbd_resources` and `drbd_devices`.
2. A `drbd_device` receives local bios, wraps them in `struct drbd_request`, and inserts embedded intervals into `read_requests` or `write_requests`.
3. Requests are placed on a connection's `transfer_log`, associated with epochs, and advanced through local-disk, network-send, peer-ack, and completion phases using counters and `rq_state`.
4. Worker threads and sender queues consume `struct drbd_work` callbacks to perform replication, bitmap I/O, resync, unplug hints, and deferred cleanup.
5. Metadata and bitmap helpers maintain superblock flags, UUID history, and resync bitmaps while `get_ldev()` / `put_ldev()` guard backing-device lifetime.
6. State and locking helpers prevent new application I/O during transitional disk/connection states, active bitmap operations, or resource suspension.

Several inlines encode subtle wakeup rules. For example, `put_ldev()` triggers `DESTROY_DISK` or `GO_DISKLESS` post-work when the last local reference drops under failure states, and `dec_ap_bio()` queues bitmap work once application I/O drains to zero.

## Dependencies
- Linux kernel primitives: block layer, sockets, RCU, IDR, timers, workqueues, crypto shash, mempools, LRU cache, wait queues, signals, and RB trees.
- DRBD-local headers: `drbd_strings.h`, `drbd_state.h`, `drbd_protocol.h`, `drbd_polymorph_printk.h`, and `drbd_interval.h`.
- The implementation bodies live across multiple compilation units, especially `drbd_main.c`, `drbd_req.c`, `drbd_receiver.c`, `drbd_worker.c`, `drbd_bitmap.c`, and `drbd_actlog.c`, all referenced through this header's declarations.

## Integration Points
- `drbd_main.c` defines many of the globals and core functions declared here, including device/connection creation, metadata synchronization, thread helpers, and workqueue utilities.
- `drbd_interval.h` is pulled in directly so requests and peer requests share the same overlap-tracking abstraction.
- The block layer integration point is `drbd_submit_bio()`, declared here and installed in `drbd_main.c`'s `block_device_operations`.
- Activity log and resync coordination is exposed through declarations such as `drbd_al_begin_io*()`, `drbd_rs_begin_io()`, `drbd_set_in_sync()`, and `drbd_set_out_of_sync()`.
- Metadata consumers use UUID and flag helpers (`drbd_uuid_set*()`, `drbd_md_mark_dirty()`, `drbd_md_sync()`), while sender/receiver paths use packet helpers (`drbd_send_*`, `conn_send_*`, `cmdname()`).
- User-visible management paths are represented through generic-netlink notification declarations and configuration structures like `struct drbd_config_context`.

## Risks
- This file centralizes invariants across many translation units; field layout changes can silently break assumptions in other files even when this header alone still compiles.
- Many helpers rely on precise locking contracts documented only implicitly, such as `__must_hold(local)` annotations or comments like "must hold `resource->req_lock`". Misuse can cause state corruption rather than local compile errors.
- The subsystem mixes bytes, sectors, bitmap bits, and extents extensively; macros like `BM_SECT_TO_BIT()` and `NODE_END`-style calculations make unit mistakes easy.
- Several inline helpers trigger side effects like wakeups, work posting, or state transitions. Reusing them without understanding those semantics can create hidden liveness bugs.
- Compile-time configuration affects behavior materially, especially `CONFIG_DRBD_FAULT_INJECTION`, `CONFIG_SMP`, and debugfs-related fields.

## Test/Build Signals
- The header has wide compile-time reach: almost any DRBD object-model mismatch will surface as build errors because structure definitions and extern prototypes are centralized here.
- It contains deliberate compile-time guards such as `#error` checks for unsupported `BITS_PER_LONG`, bitmap geometry consistency, and architecture limits around `DRBD_MAX_BIO_SIZE`.
- Sparse/locking annotations like `__must_hold(local)` and the `__CHECKER__` alternative implementation of `_get_ldev_if_state()` show that static-analysis support is expected as part of maintenance.
- Runtime assertion hooks are embedded in helpers through `D_ASSERT`, `BUG_ON`, and counter sanity expectations, providing strong failure signals when invariants break in test or production kernels.
