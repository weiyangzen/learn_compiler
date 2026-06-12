# Research: sources/linux/drivers/nvdimm/btt.c

## Purpose

This file implements the Block Translation Table data path and on-media metadata management for libnvdimm namespaces. It discovers or creates BTT arenas, maintains map/log/free-list state for power-fail atomic sector writes, exposes the translated namespace as a block disk, and attaches/detaches that runtime object to `struct nd_btt`.

## Important APIs/Data Structures

- `struct btt` is the per-device runtime handle: disk, arena list, namespace geometry, region lanes, initialization state, and namespace badblock pointer.
- `struct arena_info` holds one arena's on-media offsets, LBA geometry, free-list, read-tracking table, map locks, and detected log entry layout.
- BTT metadata is accessed through `btt_info_read()`, `btt_info_write()`, `btt_map_read()`, `btt_map_write()`, `btt_log_read()`, and `btt_flog_write()`.
- The block layer entry points are `btt_submit_bio()` and `btt_getgeo()` in `btt_fops`.
- External integration is exported through `nvdimm_namespace_attach_btt()` and `nvdimm_namespace_detach_btt()`.

## Control Flow

- Attach starts in `nvdimm_namespace_attach_btt()`: validate BTT configuration, enable namespace I/O, determine BTT version/offset, calculate raw size, and call `btt_init()`.
- `btt_init()` allocates the runtime object, discovers existing arenas via `discover_arenas()`, creates and writes metadata when no valid arenas exist, then registers the translated block disk with `btt_blk_init()`.
- Arena discovery validates superblocks, parses metadata, detects old/new log padding layout, recovers incomplete map updates from logs, initializes the free-list, read-tracking table, and map locks.
- Reads use `btt_read_pg()`: map premap to postmap, publish an RTT entry before reading, re-read the map to detect concurrent remaps, return zeros for trimmed entries, and mark media errors in the map.
- Writes use `btt_write_pg()`: acquire a region lane, choose a free block, wait for active readers of that block, write data and integrity metadata, write the flog entry, update the map atomically, and rotate the free-list entry.
- Teardown calls `btt_fini()`, which removes the disk, frees arenas, and removes debugfs state.

## Dependencies

- Uses namespace byte I/O (`nvdimm_read_bytes()`, `nvdimm_write_bytes()`), namespace capacity, namespace enable, badblock checks, and region lane helpers supplied by libnvdimm.
- Uses BTT metadata definitions from `btt.h` and shared NVDIMM objects/prototypes from `nd.h`.
- Uses block layer primitives for `gendisk`, queue limits, integrity metadata, `bio` traversal, accounting, and disk read-only propagation.
- Uses debugfs for inspecting BTT and arena geometry.

## Integration Points

- The BTT device layer in `btt_devs.c` creates `struct nd_btt`; this file turns a configured `nd_btt` plus claimed namespace into a live block device.
- `namespace_devs.c` supplies namespace disk naming and capacity/locking semantics that shape the exported disk.
- `claim.c` provides namespace I/O enablement and byte reads/writes, including poison-clearing behavior for non-atomic writes.
- `bus.c` contributes `nvdimm_check_and_set_ro()` so the BTT disk tracks region read-only state.

## Risks

- The write ordering between data write, flog write, and map update is the core consistency contract; relaxing it can break power-fail atomicity.
- Log padding detection must preserve compatibility with both pre-4.15 and newer log group layouts.
- `btt_write_pg()` busy-waits on RTT entries for a free block; mistakes in RTT invalidation or lane release can stall I/O.
- Badblock handling differs between normal data writes and atomic metadata writes, so error clearing paths must keep alignment and `NVDIMM_IO_ATOMIC` constraints intact.
- The arena lookup is linear and assumes few arenas; very large devices depend on that assumption remaining acceptable.

## Test/Build Signals

- Build requires `CONFIG_BTT` paths to compile against block, integrity, debugfs, and libnvdimm symbols.
- Runtime signals include creation of a `pmem...s` disk, debugfs entries under `btt/<btt-device>/arena*`, and successful attach through `nvdimm_namespace_attach_btt()`.
- Recovery tests should exercise interrupted writes where the flog is durable but the map update is not.
- I/O tests need aligned and misaligned `bio` segments, read-after-write, trim-flag zero-fill behavior, error-flag propagation, and namespace read-only propagation.
