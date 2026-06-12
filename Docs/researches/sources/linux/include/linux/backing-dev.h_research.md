# Research: sources/linux/include/linux/backing-dev.h

## Purpose
This header exposes the public backing-device and writeback helper API built on `backing-dev-defs.h`. It connects inodes, mappings, cgroups, and writeback workers to device-level dirty throttling and accounting.

## Important APIs/Data Structures
Important APIs include `bdi_get()`, `bdi_put()`, `bdi_register()`, `bdi_unregister()`, `bdi_alloc()`, `bdi_init()`, `wb_start_background_writeback()`, `wb_wait_for_completion()`, `inode_to_bdi()`, `inode_to_wb()`, and ratio setters such as `bdi_set_min_ratio()` and `bdi_set_max_bytes()`. Inline helpers expose writeback state, stat counters, dirty limits, current-cgroup writeback lookup, and unlocked inode-to-writeback access transactions.

## Control Flow
Callers allocate/init a BDI, register it, associate mappings or inodes, update counters, and queue background writeback. Cgroup-enabled code first tries RCU lookup of the current task's writeback domain and creates one if absent; disabled builds fall back to the root `bdi->wb`.

## Dependencies
It includes filesystem, scheduler, device, writeback, slab, and backing-device definition headers. Cgroup paths depend on memory and IO cgroup state.

## Integration Points
Filesystems, address-space writeback, inode dirtying, sync paths, block devices, and cgroup writeback all use these helpers.

## Risks
Risks include using root-BDI helpers in cgroup-aware filesystems, sleeping inside unlocked access transactions, stale cgroup association, and incorrect ratio scaling.

## Test/Build Signals
Build signals include both cgroup writeback and non-cgroup configurations. Runtime checks include dirty throttling behavior, lockdep warnings in `inode_to_wb()`, and correct writeback completion under sync and background flushes.
