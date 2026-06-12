# Research: sources/linux/drivers/md/dm-raid.c

## Purpose
`dm-raid.c` is the device-mapper target that exposes Linux MD RAID personalities through a DM table interface. It supports raid0, raid1, raid10, raid4, raid5, and raid6 variants, parses table options, manages component metadata devices and data devices, loads and writes dm-raid superblocks, configures MD runtime state, handles reshape/takeover/recovery/resize, maps bios into MD, and reports status/messages to userspace.

## Important APIs/Data Structures
- `struct raid_set` is the target context containing `struct mddev`, selected `raid_type`, constructor/runtime flags, device array, optional journal device, and size/reshape bookkeeping.
- `struct raid_dev` pairs an optional metadata `dm_dev`, a data `dm_dev`, and the MD `struct md_rdev`.
- `struct raid_type` maps user-visible names to MD level/layout/parity/minimal-device properties.
- `struct dm_raid_superblock` is dm-raid’s on-disk metadata format, including v1.9.0 reshape fields and extended failed-device bitmaps.
- `raid_ctr()` builds and starts the MD array; `raid_dtr()` stops and frees it.
- `raid_map()` delegates bios to `md_handle_request()`.
- `raid_status()`, `raid_message()`, `raid_preresume()`, `raid_resume()`, and suspend hooks implement the DM target control surface.

## Control Flow
Constructor flow begins by parsing the raid type, raid parameter count, and device count. `raid_set_alloc()` initializes the MD device and per-rdev structures. `parse_raid_params()` parses chunk size and optional flags such as sync/nosync, rebuild, recovery rates, write-mostly, stripe cache, region size, raid10 layout/copies, delta disks, data offset, and raid456 journal options. `parse_dev_params()` opens metadata/data device pairs and attaches rdevs to the MD disk list.

After initial size calculation, `analyse_superblocks()` selects the freshest metadata and `super_validate()` reconciles in-core MD state with on-disk superblocks, failed-device bits, recovery offsets, reshape fields, and bitmap settings. The constructor then decides among first-use initialization, ongoing recovery, ongoing reshape, takeover, requested reshape, rebuild, grow, shrink, or unchanged run. It configures data offsets, starts MD read-only/frozen, calls `md_run()` and `md_start()`, applies journal/stripe-cache/discard settings, and leaves resume to thaw writes and sync work.

Mapping rejects bios beyond the current MD array sectors during grow/reshape and otherwise submits to MD. Messages manipulate sync actions (`frozen`, `idle`, `resync`, `recover`, `check`, `repair`) if the set is not suspended/frozen. Resume paths update superblocks, load/resize bitmaps, start reshapes, try to revive readable faulty devices on secondary resumes, and unfreeze MD sync threads.

## Dependencies
This file depends heavily on MD internals (`md.h`, `raid1.h`, `raid5.h`, `raid10.h`, `md-bitmap.h`) and DM target APIs. It uses block-device access through `dm_get_device()`, MD superblock update/sync-thread APIs, raid456 journal helpers, bitmap operations, and kernel workqueue/module infrastructure.

## Integration Points
The target registers as `raid` and declares aliases for `dm-raid0`, `dm-raid1`, `dm-raid10`, `dm-raid4`, `dm-raid5`, and `dm-raid6`. It is driven by userspace table loads and status/message operations. Its component devices are exposed through `iterate_devices()`, and queue limits are shaped by RAID chunk and data-stripe geometry through `raid_io_hints()`.

## Risks
The constructor has many mutually constrained options; incorrect validation can allow unsafe reshape, takeover, or rebuild states. Superblock compatibility is central: v1.9.0 fields gate reshape support and extended failed-device tracking. Suspend/resume ordering is delicate because MD sync threads, writes, bitmaps, and table reloads interact. Discard support is conservative and depends on the module parameter `devices_handle_discard_safely`. Any change to MD internal APIs or flags can break this target because it directly embeds and configures `struct mddev`/`md_rdev`.

## Test/Build Signals
Signals include successful build of the dm-raid module with MD personalities. Runtime coverage should include table creation for each RAID type/layout, metadata-less and metadata-backed devices, rebuild and failed-device reloads, status table/info output, sync-action messages, suspend/resume, bitmap loading, grow/shrink, reshape/takeover paths, journaled raid456, discard capability negotiation, and I/O beyond current array size during reshape being requeued.
