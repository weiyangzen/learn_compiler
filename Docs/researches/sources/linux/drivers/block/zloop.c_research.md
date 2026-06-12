# Research: sources/linux/drivers/block/zloop.c

## Purpose
This file implements a zoned loopback block driver that represents each zone with its own backing file. It lets the kernel expose a zoned block device while preserving sequential-zone write-pointer semantics, zone-open limits, flush handling, and optional zone-append ordering.

## Important APIs/Data Structures
- `struct zloop_options`: parsed userspace control parameters such as capacity, zone geometry, base directory, queue sizing, write-cache policy, and zone-append mode.
- `struct zloop_zone`: per-zone state containing the zone file, write-pointer lock, open-zone LRU link, condition, start sector, write pointer, and flags for conventional-zone or sequential-zone error state.
- `struct zloop_device`: full device state including blk-mq tag set, gendisk, workqueue, directory handle, geometry, open-zone LRU accounting, and flexible array of zones.
- `struct zloop_cmd`: per-request async command object embedded in blk-mq request private data.
- Control device: `zloop-control` miscdevice with `add`/`remove` command parsing.

## Control Flow
- Module init registers the control miscdevice; devices are created dynamically by writing `add ...` commands to `zloop-control`.
- `zloop_ctl_write()` parses the operation, feeds `zloop_parse_options()`, and dispatches to `zloop_ctl_add()` or `zloop_ctl_remove()`.
- `zloop_ctl_add()` allocates `zloop_device`, assigns an id via `idr`, opens the backing directory, detects restore-vs-create mode, initializes every zone file with `zloop_init_zone()`, allocates blk-mq state, validates zones with `blk_revalidate_disk_zones()`, and publishes the disk.
- I/O submission enters `zloop_queue_rq()`, which rejects deleting devices, optionally pre-assigns ordered zone-append sectors, starts the request, and queues work on the device workqueue.
- `zloop_handle_cmd()` dispatches each request type. Read/write/zone-append go through `zloop_rw()`, which validates zone boundaries, repairs write-pointer state after previous sequential-zone errors, prepares sequential writes with `zloop_seq_write_prep()`, and performs file I/O via `read_iter`/`write_iter`.
- Zone management paths implement `open`, `close`, `reset`, `reset_all`, `finish`, and `report_zones`, maintaining zone conditions and an LRU list to enforce `max_open_zones`.
- Flush handling can persist safe write pointers in xattrs and sync the filesystem. Removal drops the gendisk, optionally discards volatile write cache via xattr-guided truncation, and frees all zone files and blk-mq resources.

## Dependencies
- Linux zoned block APIs, blk-mq, miscdevice control plumbing, VFS file operations, filesystem sync, truncate, xattr, and stat helpers.
- Workqueues and request-private command storage for async execution.
- Backing filesystem semantics matter for direct I/O alignment, xattr support, and file truncation behavior.

## Integration Points
- User interaction is through `/dev/zloop-control` rather than module parameters.
- Device geometry and zone reporting integrate directly with the block layer's zoned interfaces.
- Persistent safety metadata is stored in per-zone `user.zloop.wp` xattrs when `discard_write_cache` is enabled.
- Each zone maps to `cnv-XXXXXX` or `seq-XXXXXX` files under `<base_dir>/<id>/`.

## Risks
- Correctness depends on keeping file size, zone condition, and in-memory write pointer aligned after partial writes or crashes.
- Zone-open accounting is distributed across mutexes, spinlocks, and LRU lists, so ordering bugs would be hard to diagnose.
- Direct I/O compatibility depends on backing filesystem alignment properties; misalignment is rejected during setup.
- Restore mode trusts an existing directory layout and validates it incrementally, so stale or manually edited files can break device bring-up.

## Test/Build Signals
- Build signals are successful compilation against zoned block and VFS APIs plus registration of the `zloop-control` miscdevice.
- Runtime signals include successful `add` command handling, correct `report_zones` output, working zone append/open/reset operations, and kernel logs for partial writes, misaligned files, or failed xattr/sync operations.
