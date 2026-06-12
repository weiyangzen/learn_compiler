# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_dmm_tiler.c

## Purpose
This file implements OMAP DMM/TILER support: DMM register access, DRA7 errata i878 DMA-access workaround, PAT refill transaction construction/commit, TILER block reservation/pin/unpin/release, tiler address/stride/size utilities, debugfs map rendering, probe/remove, IRQ handling, and resume reinitialization.

## Important APIs/Data Structures
Public APIs include `tiler_pin()`, `tiler_unpin()`, `tiler_reserve_2d()`, `tiler_reserve_1d()`, `tiler_release()`, `tiler_ssptr()`, `tiler_tsptr()`, `tiler_align()`, `tiler_stride()`, `tiler_size()`, `tiler_vsize()`, `tiler_get_cpu_cache_flags()`, `dmm_is_available()`, optional `tiler_map_show()`, and platform driver `omap_dmm_driver`. Important state includes global `omap_dmm`, per-format `containers[]`, TCM allocation areas, `struct refill_engine`, `struct dmm_txn`, `struct pat`, and geometry data for 8/16/32-bit/page modes.

## Control Flow
Probe allocates global DMM state, maps MMIO, handles DRA7 i878 workaround setup, reads PAT hardware info/geometry, initializes DMM view registers, allocates a dummy page and per-engine refill buffers, creates refill engines, initializes TCM containers, assigns containers per TILER format, requests IRQ, enables PAT interrupts, and fills all LUTs with the dummy page. Reservation converts pixel dimensions/alignment to TILER slots, reserves a TCM area, and tracks the block. Pinning calls `fill()`, which creates a refill transaction, slices TCM areas, appends PAT descriptors/data page addresses with optional roll, commits the transaction, waits for completion, and releases the engine. Unpin fills the area with dummy page entries. IRQ handling acknowledges PAT status, logs errors, completes engine completions, and releases async engines. Remove disables interrupts, frees active allocations, TCMs, engines, refill memory, dummy page, workaround DMA resources, MMIO, and global state.

## Dependencies
It depends on Linux DMA mapping/engine APIs, IRQ/completion/waitqueue/list/slab/vmalloc utilities, OF platform matching, DRM logging, `omap_dmm_tiler.h`, `omap_dmm_priv.h`, and TCM allocator functions such as `sita_init()`, `tcm_reserve_2d()`, `tcm_reserve_1d()`, `tcm_free()`, and slice iteration macros.

## Integration Points
GEM and framebuffer code use TILER reservations, pinned page programming, stride/address helpers, CPU cache flags, and DMM availability. fbdev ywrap scrolling relies on GEM rolling backed by DMM page remapping. Debugfs registers `tiler_map_show()` when DMM is available. `omap_drv.c` registers `omap_dmm_driver` before the main DRM platform driver.

## Risks
Global singleton state means only one DMM instance is supported. Async fills are forcibly disabled because the async path can silently fail and leak engines. The DRA7 i878 workaround depends on a DMA memcpy channel and falls back to direct MMIO on transfer errors. PAT descriptor addresses are written as 32-bit values, with a FIXME for addresses above 32 bits. Engine allocation and completion are timeout-sensitive and can deadlock if engines leak. Removal frees tracked blocks without requiring callers to unpin first.

## Test/Build Signals
Build signals include DMM/TILER compiling with DMA engine and TCM support. Runtime signals include probe logs showing PAT entries initialized, `dmm_is_available()` true, successful TILER reservations/pins, no refill timeout/error logs, working rotated/tiled scanout, fbdev ywrap scrolling when enabled, `tiler_map` debugfs output, and resume refilling all LUTs.
