# Research: sources/linux/drivers/block/drbd/drbd_debugfs.c

## Purpose
`drbd_debugfs.c` implements DRBD’s debugfs observability surface. It creates a hierarchy of resource-, connection-, device-, and peer-device-specific files that expose live request state, metadata I/O, bitmap I/O, callback history, activity-log state, resync state, and version information.

## Important APIs/data structures
- Global debugfs roots: `drbd_debugfs_root`, `drbd_debugfs_version`, `drbd_debugfs_resources`, and `drbd_debugfs_minors`.
- Core lifecycle entry points: `drbd_debugfs_init()`, `drbd_debugfs_cleanup()`, `drbd_debugfs_resource_add()/cleanup()`, `drbd_debugfs_connection_add()/cleanup()`, `drbd_debugfs_device_add()/cleanup()`, and `drbd_debugfs_peer_device_add()/cleanup()`.
- Rendering helpers such as `seq_print_request_state()`, `seq_print_one_request()`, `seq_print_resource_pending_meta_io()`, `seq_print_resource_pending_bitmap_io()`, and `seq_print_peer_request()` format live internal data into `seq_file` output.
- `drbd_single_open()` is an important safety wrapper: it verifies that the debugfs dentry is still linked and acquires the target object’s `kref` before exposing it through `single_open()`.
- File-operation tables like `in_flight_summary_fops`, `connection_callback_history_fops`, and the macro-generated per-device fops define the exported files.

## Control flow
- Global setup in `drbd_debugfs_init()` creates `/sys/kernel/debug/drbd`, plus `version`, `resources`, and `minors`.
- When DRBD resources, connections, devices, and peer devices are created, their respective `*_add()` functions create subdirectories and files under the global root. The structure is hierarchical: resources contain volumes and connections, connections expose peer views, devices get both volume directories and minor-number symlinks.
- Read operations enter through debugfs file operations, which call `drbd_single_open()` for object lifetime protection, then render state through a `show()` callback.
- Show functions snapshot various live queues and counters under the appropriate locks: request queues under `req_lock`, metadata I/O state from `device->md_io`, bitmap I/O from `pending_bitmap_io`, activity-log/resync LRU state through `lc_seq_*`, and protocol/build version data from DRBD constants and `drbd_buildtag()`.
- Teardown removes files/directories in reverse order with `drbd_debugfs_remove()` wrappers that null out stored dentries.

## Dependencies
- Linux `debugfs`, `seq_file`, `list`, `jiffies`, and networking TCP socket internals for buffer statistics.
- DRBD internal headers `drbd_int.h`, `drbd_req.h`, and `drbd_debugfs.h`.
- Object lifetime management through `kref` and DRBD destroy callbacks (`drbd_destroy_resource`, `drbd_destroy_connection`, `drbd_destroy_device`).

## Integration points
- Reads the state maintained by `drbd_actlog.c` and `drbd_bitmap.c`, especially pending metadata I/O, pending bitmap I/O, activity-log extents, and resync extents.
- Exposes request and peer-request state from the core DRBD request engine, making it a diagnostic bridge to `drbd_req.c`, worker/receiver threads, and network transport state.
- The version file combines `drbd_buildtag()` with DRBD release and protocol constants, linking build metadata to runtime inspection.
- Conditional build integration is controlled by the Makefile and `CONFIG_DEBUG_FS`; when omitted, `drbd_debugfs.h` supplies no-op stubs.

## Risks
- The file intentionally reads highly dynamic state with limited locking to avoid excessive disruption. Output can therefore be stale or only approximately ordered under heavy load.
- Lifetime handling is subtle: without the `drbd_single_open()` kref acquisition and dentry positivity checks, debugfs races could dereference freed DRBD objects.
- Debugfs is diagnostic-only and not a stable userspace ABI; tooling that depends on exact output formatting is brittle. The file itself notes a version bump requirement whenever file formats change.

## Test/build signals
- Many show functions emit an explicit `v: 0` header and comments reminding maintainers to bump it on format changes; that is the clearest compatibility signal.
- Build-time inclusion depends on `CONFIG_DEBUG_FS`, and the Makefile conditionally links this object only when enabled.
- Runtime signals include readable summaries for in-flight I/O, callback timing history, oldest requests, AL/resync extent dumps, and version metadata, all useful for integration or regression diagnostics.
