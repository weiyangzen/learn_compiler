# Research: sources/linux/drivers/gpu/drm/lima/lima_l2_cache.c

## Purpose
This file initializes, flushes, and resumes Mali L2 cache IP blocks for Lima.

## Important APIs/Data Structures
Local helpers read/write cache registers. `lima_l2_cache_flush` uses `ip->data.lock` to serialize `LIMA_L2_CACHE_COMMAND_CLEAR_ALL` and waits for idle. Lifecycle functions call `lima_l2_cache_hw_init`, which flushes, enables access/read allocation, and sets max reads.

## Control Flow
Initialization special-cases `lima_ip_l2_cache2`: it returns `-ENODEV` unless PP4-PP7 exists. It initializes the spinlock, reads and logs cache size/ways/line/bus width, then performs hardware init. Resume repeats hardware init. Suspend/fini are empty.

## Dependencies
It depends on `readl_poll_timeout`, Lima device/IP metadata, and L2 cache register constants.

## Integration Points
`lima_device.c` initializes L2 cache IPs and attaches them to GP/PP scheduler pipes. Scheduler paths outside this file can flush L2 caches around task execution or recovery.

## Risks
Flush timeout is short and hardware-dependent. The `lima_ip.data` union is used as a spinlock for L2 caches, so it must not overlap with other per-IP meanings. Multi-L2 Mali-450 mapping must match PP group topology.

## Test/Build Signals
Build validates register constants. Runtime signals include cache-size logging, timeout-free flush during init/resume, and stable rendering without stale-cache artifacts.
