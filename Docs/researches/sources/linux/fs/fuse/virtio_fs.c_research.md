# Research: sources/linux/fs/fuse/virtio_fs.c

## Purpose
Implements the virtio-fs transport and filesystem registration layer: virtio device discovery, sysfs instance exposure, FUSE request submission over virtqueues, DAX window setup, mount context parsing, superblock construction, and module lifecycle.

## Important APIs and Data Structures
- `struct virtio_fs` represents one virtio filesystem device instance with tag, virtqueues, CPU-to-queue map, DAX device, and shared-memory window.
- `struct virtio_fs_vq` stores per-virtqueue state: queue pointer, locks, queued/completed request lists, work items, FUSE device, connection state, in-flight count, and sysfs kobject.
- `virtio_fs_probe()` and `virtio_fs_remove()` are the virtio driver lifecycle callbacks.
- `virtio_fs_send_req()`, `virtio_fs_send_forget()`, and `virtio_fs_enqueue_req()` implement `struct fuse_iqueue_ops`.
- `virtio_fs_fill_super()`, `virtio_fs_get_tree()`, and `virtio_fs_init_fs_context()` implement the `virtiofs` filesystem mount path.
- `virtio_fs_dax_ops` maps the virtio shared-memory cache window for FUSE DAX.

## Control Flow
Probe allocates a `virtio_fs`, reads and validates the device tag, sets up hiprio and request virtqueues, maps CPUs to request queues, optionally initializes a DAX device from the virtio shared-memory cache region, marks the device ready, and adds a sysfs/list instance. Removal removes the instance from the global list, stops queues, drains requests, resets the virtio device, deletes virtqueues, and drops kobject references.

Mount lookup uses `fsc->source` as the tag, finds the matching instance under `virtio_fs_mutex`, allocates a FUSE connection and mount, initializes `fuse_iqueue` with virtio callbacks, limits FUSE request pages to virtqueue capacity, and either reuses or fills a superblock. Filling allocates one `fuse_dev` per virtqueue, validates DAX mode, calls common FUSE superblock setup, installs FUSE devices, starts queues, and sends `FUSE_INIT`.

Request submission assigns a unique id, selects a request virtqueue by CPU mapping, builds scatter-gather lists from FUSE headers, inline args, and folios, uses an arg bounce buffer for non-page args, adds the request to the virtqueue, and tracks it in the FUSE processing hash. Full queues are retried from worker context. Completion workers validate response headers, copy output args from the bounce buffer, zero unused output folio ranges when requested, clear sent state, end the FUSE request, and decrement in-flight accounting. Forget requests use the hiprio queue and are freed on completion.

## Dependencies
Depends on virtio core, virtqueue APIs, Linux fs_context/parser APIs, sysfs/kobject infrastructure, workqueues, scatterlists, FUSE core internals, DAX and dev_pagemap support, CPU affinity helpers, and optional PM sleep callbacks.

## Integration Points
Registers both a virtio driver for `VIRTIO_ID_FS` and a filesystem type named `virtiofs`. It exposes devices under `/sys/fs/virtiofs`, including queue attributes and uevents with `TAG=...`. It plugs into FUSE through `fuse_conn_init()`, `fuse_fill_super_common()`, `fuse_send_init()`, and `fuse_dev_install()`.

## Risks
Queue teardown and mount/removal are serialized by `virtio_fs_mutex`, but request completion also runs asynchronously; connected flags, in-flight completions, and drain paths are critical. Scatter-gather sizing must match virtqueue limits and FUSE arg layout. DAX setup depends on a valid shared-memory cache region and must be disabled or rejected consistently based on mount mode. Suspend/resume explicitly returns unsupported for freeze. Response validation catches short, length-mismatched, or wrong-unique replies.

## Test and Build Signals
Build signals include virtio, FUSE, fs_context, sysfs, and optional DAX APIs. Runtime signals include discovery logs for tags, sysfs entries under `/sys/fs/virtiofs`, successful `mount -t virtiofs <tag>`, `FUSE_INIT` completion, balanced in-flight request counters during unmount/removal, DAX mount rejection when no cache window exists, and warnings for malformed virtqueue responses.
