# Research: sources/linux/drivers/block/drbd/drbd_main.c

## Purpose
This file is DRBD's central implementation unit for module initialization, device/resource/connection lifecycle, transfer-log handling, kernel-thread management, packet construction/transmission, metadata superblock I/O, bitmap-wide operations, global memory pools, and optional fault injection. It effectively wires the internal contracts from `drbd_int.h` into concrete block-device and replication behavior.

## Important APIs/Data Structures
- Module/global state:
  - `drbd_devices`, `drbd_resources`, `resources_mutex`, shared mempools and biosets, `drbd_ratelimit_state`, and module parameters such as `drbd_minor_count` and `drbd_usermode_helper`.
  - `drbd_ops`: block-device operations table installing `drbd_submit_bio`, `drbd_open`, and `drbd_release`.
- Transfer-log and request-epoch helpers:
  - `tl_release()`, `_tl_restart()`, `tl_restart()`, `tl_clear()`, `tl_abort_disk_io()`.
- Thread lifecycle:
  - `drbd_thread_setup()`, `drbd_thread_init()`, `drbd_thread_start()`, `_drbd_thread_stop()`, `drbd_thread_current_set_cpu()`.
- Device and resource lifecycle:
  - `drbd_init_set_defaults()`, `drbd_device_cleanup()`, `drbd_create_resource()`, `conn_create()`, `drbd_create_device()`, `drbd_delete_device()`, `drbd_destroy_device()`, `drbd_destroy_connection()`, `drbd_cleanup()`, `drbd_init()`.
- Memory and work infrastructure:
  - `drbd_create_mempools()`, `drbd_destroy_mempools()`, `drbd_init_workqueue()`, `drbd_flush_workqueue()`, retry workqueue support, and per-device ordered submitter initialization.
- Metadata and bitmap management:
  - `drbd_md_write()`, `drbd_md_sync()`, `drbd_md_read()`, `drbd_md_mark_dirty()`, UUID helpers, metadata flag helpers, `w_bitmap_io()`, `drbd_queue_bitmap_io()`, `drbd_bitmap_io()`.
- Synchronization and utility helpers:
  - `drbd_wait_misc()`, `lock_all_resources()`, `unlock_all_resources()`, `_drbd_insert_fault()`, `cmdname()`.

## Control Flow
- Module bring-up:
  1. `drbd_init()` validates `drbd_minor_count`, registers the DRBD block major, initializes global registries and mutexes, registers generic netlink, creates slab caches/mempools/biosets, creates `/proc/drbd`, starts the retry workqueue, and initializes debugfs.
  2. Failures funnel into `drbd_cleanup()` for centralized teardown.
- Resource/connection/device creation:
  1. `conn_create()` allocates sockets, a `current_epoch`, sender workqueue, and three kernel-thread descriptors, then creates the owning resource and links the connection into it.
  2. `drbd_create_device()` allocates the volume object, initializes defaults, allocates a `gendisk`, metadata page, bitmap state, global/resource/connection IDR entries, per-connection `peer_device` objects, and the single-threaded submitter workqueue, then publishes the disk with `add_disk()`.
  3. Failure paths unwind in reverse order with refcount drops and `synchronize_rcu()`.
- Open/release path:
  1. `drbd_open()` serializes with `drbd_main_mutex`, checks `device->state.role` under `req_lock`, rejects writes to non-primary devices, and increments `open_cnt` on success.
  2. `drbd_release()` decrements `open_cnt`.
- Transfer-log progression:
  1. Requests accumulate on `connection->transfer_log` with epoch numbers.
  2. `tl_release()` validates incoming barrier acknowledgements against the oldest unacknowledged epoch and request count.
  3. On match, it walks all matching-epoch requests and dispatches `_req_mod(..., BARRIER_ACKED, ...)`.
  4. On mismatch, it forces `C_PROTOCOL_ERROR`.
  5. Connection loss paths call `tl_clear()` / `_tl_restart()` to replay a uniform event across outstanding requests.
- Thread lifecycle:
  1. `drbd_thread_start()` grabs module/resource/connection references, marks the thread running, creates a kthread, and wakes it.
  2. `drbd_thread_setup()` sets the thread name, enables stop/reconfiguration signals, runs the thread function, and either restarts or completes shutdown based on `t_state`.
  3. `_drbd_thread_stop()` transitions to `EXITING` or `RESTARTING`, signals the task, and optionally waits for completion.
- Metadata update flow:
  1. State changes call `drbd_md_mark_dirty()`, which sets `MD_DIRTY` and arms `md_sync_timer`.
  2. `md_sync_timer_fn()` posts `MD_SYNC` work to the device's connection worker.
  3. `drbd_md_sync()` clears the dirty bit, takes a backing-device reference, obtains a metadata buffer, writes the packed on-disk superblock through `drbd_md_write()`, and updates cached `la_size_sect`.
  4. `drbd_md_read()` runs during attach, reads the superblock, validates magic/layout/bitmap geometry, imports UUIDs and offsets, and updates `peer_max_bio_size` when still disconnected.
- Bitmap-wide I/O flow:
  1. `drbd_queue_bitmap_io()` records a bitmap callback plus lock mode, sets `BITMAP_IO`, and either queues work immediately or waits for application I/O to drain.
  2. `w_bitmap_io()` acquires the local device, locks the bitmap, runs the chosen callback, clears bitmap state flags, wakes waiters, and invokes the completion callback.
  3. `drbd_bitmap_io()` provides the synchronous non-worker equivalent around `drbd_suspend_io()` / `drbd_resume_io()`.
- Module teardown:
  1. `drbd_cleanup()` removes `/proc/drbd`, destroys retry infrastructure, unregisters generic netlink, deletes all devices, frees remaining resources, tears down debugfs and mempools, unregisters the block major, and destroys the IDR.

## Dependencies
- Kernel facilities: module subsystem, block layer, sockets, kthreads, workqueues, generic netlink registration helpers, procfs, timers, mempools, biosets, crypto APIs, RCU, and IDR.
- DRBD-local headers and modules:
  - `drbd_int.h` for nearly all internal types and declarations.
  - `drbd_protocol.h`, `drbd_req.h`, `drbd_vli.h`, and `drbd_debugfs.h`.
  - Many callbacks declared in other files are invoked here, including `_req_mod`, `drbd_receiver`, `drbd_worker`, `drbd_ack_receiver`, bitmap functions, state change helpers, and debugfs hooks.

## Integration Points
- Acts as the implementation site for many `extern` declarations exported through `drbd_int.h`.
- Exposes the block device to the kernel through `register_blkdev()` and `add_disk()`.
- Coordinates with `drbd_req.c` via `_req_mod` and submitter work.
- Coordinates with `drbd_receiver.c` and `drbd_worker.c` through thread startup, send/receive helpers, and posted work bits.
- Coordinates with `drbd_bitmap.c` and `drbd_actlog.c` through bitmap locking, whole-bitmap write/read operations, and UUID/metadata flags that determine future resync behavior.
- Connects to admin/control-plane code via generic netlink registration, `drbd_config_context`, and exported lookup helpers such as `drbd_find_resource()` and `conn_get_by_addrs()`.
- Fault injection integrates through the inline `drbd_insert_fault()` wrapper declared in `drbd_int.h` and consumed by bio submission helpers elsewhere.

## Risks
- This file contains many subsystem-critical unwind paths. A missing refcount drop or cleanup step in device/connection creation can leak kernel objects or leave half-published state in IDRs and lists.
- Transfer-log validation in `tl_release()` is intentionally strict; protocol drift or list corruption escalates directly to `C_PROTOCOL_ERROR`.
- Metadata layout handling is fragile by design. `drbd_md_read()` and `check_offsets_and_sizes()` enforce exact assumptions about offsets, stripe geometry, and bitmap coverage, so format changes require synchronized updates across userspace tooling and other DRBD code.
- Bitmap I/O freezes or gates application I/O. Mismanaging `BITMAP_IO` / `BITMAP_IO_QUEUED` or failing to wake waiters can deadlock front-end requests.
- Thread stop/restart logic depends on subtle state transitions under spinlock plus signal delivery. Regressions here can orphan threads or restart them against stale state.
- Many operations run under `req_lock` or rely on comments like "must hold" rather than stronger type-level guarantees, so maintenance mistakes can create races that are hard to test deterministically.

## Test/Build Signals
- `drbd_init()` logs clear startup success/failure signals, including version/build tag and block-major registration.
- Build-time assertions guard metadata layout in `drbd_md_sync()` with `BUILD_BUG_ON(UI_SIZE != 4)` and `BUILD_BUG_ON(sizeof(struct meta_data_on_disk) != 4096)`.
- The file contains numerous runtime assertions and diagnostics: `D_ASSERT`, explicit error logs in cleanup and validation paths, and warning messages around unusual UUID or bitmap states.
- Fault injection under `CONFIG_DRBD_FAULT_INJECTION` provides a built-in mechanism to exercise metadata, resync, data, bitmap-allocation, and receive-corruption failure paths without external harness changes.
- The implementation registers `module_init(drbd_init)` and `module_exit(drbd_cleanup)`, so successful module load/unload is itself a coarse integration signal for the lifecycle code in this file.
