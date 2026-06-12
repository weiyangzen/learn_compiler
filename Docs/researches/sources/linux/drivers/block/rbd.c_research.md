# Research: sources/linux/drivers/block/rbd.c

## Purpose
Implements the Linux RADOS Block Device client driver for Ceph. The file covers mapping and unmapping images through sysfs, probing image metadata for both format 1 and format 2 layouts, exposing each image as a block device, translating block requests into object-level Ceph OSD operations, and maintaining distributed watch/lock state for mutable images.

## Important APIs/Data Structures
- `struct rbd_device`: the central runtime object, holding block-device identity, Ceph client handle, image header/layout state, watch/lock state, object-map state, parent-image linkage, blk-mq resources, and sysfs device state.
- `struct rbd_spec`: immutable image identity tuple `(pool_id, image_id, snap_id)` plus the user-facing names used to derive those IDs.
- `struct rbd_image_header`: in-memory metadata such as object prefix, object order, striping info, features, size, and snapshot context.
- `struct rbd_img_request`: one block-layer request expanded into one or more object requests, with its own state machine for lock acquisition and object-request completion.
- `struct rbd_obj_request`: a single object extent operation with separate read/write/copyup state machines.
- Entry points: `rbd_queue_rq()`, `rbd_queue_workfn()`, `do_rbd_add()`, `do_rbd_remove()`, `rbd_init()`, `rbd_exit()`.
- Metadata and lifecycle helpers: `rbd_dev_image_probe()`, `rbd_dev_refresh()`, `rbd_dev_device_setup()`, `rbd_init_disk()`, `rbd_register_watch()`, `rbd_try_acquire_lock()`.

## Control Flow
Module startup begins in `rbd_init()`: it verifies `libceph` compatibility, creates slab caches, allocates a workqueue, optionally reserves a shared block major when `single_major` is enabled, and registers the `rbd` bus/control interface in sysfs. Mapping a device happens via sysfs store methods that feed `do_rbd_add()`. That path parses Ceph and RBD options, obtains or shares an `rbd_client`, resolves the pool ID, creates an `rbd_device`, marks read-only mappings as needed, probes the image metadata, sets up the disk, acquires any initial lock state, and finally publishes both the sysfs device and the gendisk.

Image probing is centered in `rbd_dev_image_probe()`. It resolves the image ID and format, builds the header object name, optionally registers a Ceph watch for mutable mappings, reads header metadata, initializes object layout, fills in snapshot names or IDs, sets the active mapping size, loads the object map for snapshot mappings, and recursively discovers parent images when layering is enabled. Refreshes triggered by notifications or explicit sysfs writes re-read header and parent information through `rbd_dev_refresh()`, then update the in-memory header and visible disk size under `header_rwsem`.

The I/O path starts with `rbd_queue_rq()`, which converts the block op into an internal read/write/discard/zeroout type, rejects writes on read-only mappings, initializes an `rbd_img_request`, and queues work on `rbd_wq`. `rbd_queue_workfn()` captures a consistent image header snapshot, maps the linear request into object extents, and starts the image-request state machine in `rbd_img_handle_request()`.

`rbd_img_request` first resolves exclusive-lock needs, then drives all `rbd_obj_request` instances for the request. Reads go through `rbd_obj_advance_read()`: the code consults the object map when available, submits object reads to Ceph OSDs, and on `ENOENT` either zero-fills holes or recursively reads the parent image when layering overlap exists. Writes go through `rbd_obj_advance_write()`: they may update the object map before and after I/O, submit the main object operation, and if a target object does not yet exist in a layered image they enter the copyup state machine that reads parent data, updates snapshot object maps, and issues copyup plus modification writes. Completion unwinds pending subrequests and ends the original blk-mq request once the whole image request finishes.

Distributed coordination is handled by watch and lock state machines. For writable/exclusive-lock-enabled images, `rbd_try_acquire_lock()` attempts to lock the header object, determines whether an existing owner is dead, may request or break locks, and runs post-acquire refresh/object-map open steps. Notifications received by `rbd_watch_cb()` feed lock-owner updates, lock-release requests, and header refreshes back into the local device state. Removal through `do_rbd_remove()` marks the mapping as removing, optionally freezes and kills the queue when forced, deletes the disk, unregisters the device, releases watches and locks, tears down parent links, and destroys the `rbd_device`.

## Dependencies
- Ceph client stack: `libceph`, OSD requests, object locators/IDs, watch notifications, class-lock helpers, monitor blocklisting, and snapshot contexts.
- Linux block layer: blk-mq tag sets, request queues, queue limits, disk capacity updates, read-only disk flags, discard/write-zeroes capabilities.
- Kernel workqueues, completions, rwsems, mutexes, spinlocks, IDA allocation, and sysfs device/bus registration.
- On-disk and protocol constants from `rbd_types.h`, including naming prefixes, object-state constants, and format-1 header layouts.

## Integration Points
- Exposes control-plane operations through the `rbd` bus sysfs files rather than a traditional ioctl interface; mapping and unmapping are user-driven by writing formatted strings.
- Shares `rbd_client` instances across devices, so multiple mapped images can reuse one Ceph connection context.
- Hooks deeply into Ceph image features: layering, striping v2, exclusive lock, object map, fast-diff, deep flatten, and data pools all alter probe or I/O behavior.
- Publishes many per-device sysfs attributes such as size, features, pool, snap, parent, and refresh, making the driver observable and refreshable after mapping.
- Integrates block semantics with object-store realities by translating a single request into multiple object requests, parent reads, copyups, and object-map updates.

## Risks
- The file contains several interacting state machines: image request progress, object read/write/copyup flow, watch state, and exclusive-lock ownership. Small changes can create deadlocks, leaked pending counts, or completion paths that never wake the original request.
- Correctness depends on distributed coordination with remote clients. Lock-owner discovery, watcher correlation, and blocklisting logic are all failure-sensitive and can misbehave under split-brain or stale-watch conditions.
- Layered images add fallback reads from parents and copyup writes; bugs there risk silent data divergence rather than simple request failure.
- Size, snapshot context, and parent overlap can change under refresh. The driver uses `header_rwsem` carefully, but any missing synchronization around header-derived fields would be user-visible immediately.
- Object-map optimization shortcuts I/O based on metadata hints. If object-map state is stale or incorrectly updated, reads can assume holes incorrectly or writes can mis-track existence state across snapshots.

## Test/Build Signals
- Build signals come from tight coupling to `libceph`, blk-mq, and sysfs APIs; compile failures often reveal interface drift quickly because this file touches many Ceph entry points.
- Runtime control-plane signals include `loaded` logs, `rbd add` / `rbd remove` success, per-device sysfs attribute population, and capacity/feature logging after a map succeeds.
- I/O-path signals include blk-mq request completion, object-map update warnings, lock-acquisition warnings, and refresh warnings emitted from watch callbacks.
- Cluster-aware testing is essential: read/write/discard/zeroout against normal images, layered clones, snapshots, lock contention between clients, watch error recovery, and forced removal while I/O is in flight.
