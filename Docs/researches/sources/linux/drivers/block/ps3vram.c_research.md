# Research: sources/linux/drivers/block/ps3vram.c

## Purpose
Implements a PS3 block device backed by RSX video RAM. The driver allocates GPU memory through LV1, maps an XDR staging buffer into the GPU address space, moves data with GPU DMA commands, and presents the resulting storage as a small block device with an in-memory cache.

## Important APIs/Data Structures
- `struct ps3vram_priv`: owns the gendisk, LV1 memory/context handles, MMIO mappings, XDR buffer, FIFO pointers, cache, and serialized bio list.
- `struct ps3vram_cache` and `struct ps3vram_tag`: track a fully associative software cache over VRAM pages, including dirty/present flags and hit/miss counters.
- Ring/DMA helpers: `ps3vram_begin_ring()`, `ps3vram_fire_ring()`, `ps3vram_upload()`, `ps3vram_download()`, `ps3vram_notifier_wait()`.
- Cache helpers: `ps3vram_cache_match()`, `ps3vram_cache_load()`, `ps3vram_cache_evict()`, `ps3vram_cache_flush()`.
- Block path: `ps3vram_submit_bio()`, `ps3vram_do_bio()`, `ps3vram_read()`, `ps3vram_write()`.
- Lifecycle: `ps3vram_probe()`, `ps3vram_remove()`, `ps3vram_init()`, `ps3vram_exit()`.

## Control Flow
Module initialization registers a block major and a PS3 system-bus driver after confirming PS3 LV1 firmware support. On probe, `ps3vram_probe()` allocates private state, reserves a 1 MiB-aligned XDR buffer, opens the HV GPU device, allocates RSX memory based on the configurable `size=` module parameter, allocates a GPU context, maps the XDR buffer into the GPU I/O aperture, and ioremaps control/report pages.

After the memory plumbing is ready, the driver initializes the command ring, binds upload/download DMA subchannels, waits for the GPU to accept the setup, creates the software cache, exposes a `/proc/ps3vram` stats file, allocates a gendisk, and adds it to the block layer. The exported capacity is simply the amount of VRAM successfully allocated.

I/O is bio-based rather than blk-mq based. `ps3vram_submit_bio()` appends bios to `priv->list` under a spinlock and lets only the first caller become the worker. That worker loops through `ps3vram_do_bio()`, which walks bio segments, converts each to read or write operations, and then advances to the next queued bio until the list is empty.

Logical reads and writes operate through the cache. `ps3vram_cache_match()` aligns a logical address to a cache page, searches for a present tag, and on miss picks a pseudo-random entry, flushes it if dirty, and downloads the replacement page from VRAM. `ps3vram_read()` copies bytes from the cache-backed XDR buffer to the bio segment; `ps3vram_write()` copies bytes in the opposite direction and marks the cache entry dirty. Dirty data is not pushed back immediately; it is written to VRAM on eviction or final cleanup through `ps3vram_cache_flush()`.

Removal reverses the probe path: delete the disk, remove `/proc` state, flush and free the cache, unmap MMIO windows, tear down GPU context and memory, close the HV device, free the XDR buffer, and release private state.

## Dependencies
- PS3 platform interfaces: `asm/lv1call.h`, `asm/ps3.h`, `asm/ps3gpu.h`, `asm/cell-regs.h`, and the shared `ps3_gpu_mutex`.
- Linux block layer bio submission hooks and gendisk registration.
- Procfs for cache hit/miss observability.
- MMIO and DMA-style GPU command submission primitives (`ioremap`, `ioread32be`, `iowrite32be`, delays, sleeps).

## Integration Points
- Matches the PS3 GPU RAM-disk device through `PS3_MATCH_ID_GPU` and `PS3_MATCH_SUB_ID_GPU_RAMDISK`.
- Exposes a standard block device while internally depending on RSX blit/DMA machinery rather than storage hardware.
- Shares the global PS3 GPU mutex with other PS3 graphics users, so ring submission is coordinated with the rest of the PS3 graphics stack.
- Publishes cache statistics via `/proc/ps3vram`, which is the main runtime observability hook for this driver.

## Risks
- Dirty data lives in the software cache until eviction or teardown, so crashes or abrupt removal can lose recent writes.
- Cache replacement is pseudo-random, not LRU or CLOCK, which can make performance unstable under patterned workloads.
- The driver assumes low-memory bio access (`bvec_virt()` comment explicitly says no highmem handling), tying correctness to the PS3 ppc64 environment.
- GPU notifier or FIFO timeouts degrade into warnings and generic I/O failures; there is little recovery once the DMA path wedges.
- The `size` module parameter is trimmed down in 1 MiB steps until allocation succeeds, so the exported disk size may be smaller than requested without a hard failure.

## Test/Build Signals
- Compile coverage should exercise PS3 GPU/LV1 interfaces and catch drift in block-layer bio callbacks.
- Probe-time logs reveal allocation size, channel initialization, cache creation, and major registration, which together confirm the full bring-up path.
- `/proc/ps3vram` hit/miss counters provide a lightweight runtime signal that the cache path is active.
- Cleanup correctness is signaled indirectly by successful disk removal without DMA timeout or MMIO warnings.
