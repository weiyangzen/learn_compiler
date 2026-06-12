# Research: sources/linux/drivers/block/aoe/aoeblk.c

## Purpose
This file is the block-layer front-end for the AoE driver. It turns discovered AoE targets into Linux block devices, exposes device state via sysfs/debugfs, allocates `blk-mq` queues and gendisks, and hands queued requests to the AoE command engine.

## Important APIs/Data Structures
- Sysfs/debugfs helpers: `aoedisk_show_state`, `aoedisk_show_mac`, `aoedisk_show_netif`, `aoedisk_show_fwver`, `aoedisk_show_payload`, `aoe_debugfs_show`.
- Block entry points: `aoeblk_open`, `aoeblk_release`, `aoeblk_ioctl`, `aoeblk_getgeo`, `aoeblk_queue_rq`.
- Device creation path: `aoeblk_gdalloc(void *vp)`.
- Global resources: `buf_pool_cache`, `aoe_debugfs_dir`, `aoeblk_mutex`, and tunable `aoe_maxsectors`.
- The code centers on `struct aoedev` fields such as `gd`, `blkq`, `rq_list`, `bufpool`, and flag bits like `DEVFL_GDALLOC`, `DEVFL_GD_NOW`, and `DEVFL_UP`.

## Control Flow
- `aoeblk_init()` creates the slab cache for `struct buf` objects and the top-level debugfs directory.
- AoE discovery and ATA identify handling in `aoecmd.c` eventually mark a device with `DEVFL_GDALLOC` and queue sleepable work. `aoecmd_sleepwork()` then calls `aoeblk_gdalloc()`.
- `aoeblk_gdalloc()` serializes with device flags, creates a mempool for buffers, allocates a `blk_mq_tag_set`, allocates a disk/queue, fills disk metadata, sets capacity, and publishes the disk via `device_add_disk()` with custom sysfs attributes.
- Request submission enters via `aoeblk_queue_rq()`, which rejects down devices, otherwise enqueues the request on `d->rq_list` and immediately kicks `aoecmd_work(d)` to begin AoE framing and transmission.
- Open/release maintain `nopen`; final close triggers a config rediscovery packet through `aoecmd_cfg()` so the driver can refresh state after users go away.
- `aoeblk_exit()` removes debugfs state and destroys the buffer slab cache after higher layers have already torn down devices.

## Dependencies
- Linux block layer and `blk-mq`.
- AoE device state from `aoe.h`.
- Request execution and rediscovery hooks from `aoecmd.c`.
- Debug visibility via sysfs and debugfs.

## Integration Points
- `aoemain.c` calls `aoeblk_init()`/`aoeblk_exit()`.
- `aoecmd.c` calls `aoeblk_gdalloc()` from sleepable work when a device’s capacity becomes known.
- `aoedev.c` tears down the resulting gendisk and tag set during flush/removal.

## Risks
- Disk allocation is intentionally deferred until ATA identify succeeds; bugs in flag transitions (`DEVFL_GDALLOC`, `DEVFL_GD_NOW`, `DEVFL_NEWSIZE`) can strand a discovered device without a gendisk.
- Request queuing assumes `aoecmd_work()` can make progress immediately under the device spinlock; congestion or target starvation is handled elsewhere but failures show up first here.
- Device state reporting pulls data from mutable AoE target arrays and can show partial information when devices are mid-reconfiguration.

## Test/Build Signals
- Build inclusion comes from `drivers/block/aoe/Makefile`.
- Visible runtime signals include block devices named `etherd/eX.Y`, sysfs attributes, debugfs entries, and correct request completion through `blk-mq`.
- Failure logs typically mention inability to allocate a bufpool, tag set, or block queue.
