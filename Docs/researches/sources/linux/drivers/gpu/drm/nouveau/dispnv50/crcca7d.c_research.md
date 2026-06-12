# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crcca7d.c

## Purpose
This file implements the Blackwell/CA7D CRC backend. It differs from earlier backends by programming physical notifier surface addresses instead of legacy context DMA objects.

## Important APIs/Data Structures
- `crcca7d_set_ctx()` enables or disables a physical CRC notifier surface address using `ctx->mem.addr`.
- `crcca7d_set_src()` programs NVCA7D CRC control for SOR, SF, or disable, and calls `crcca7d_set_ctx()` as needed.
- `crcca7d` reuses c37d entry extraction, completion detection, flip threshold, entry count, and notifier length.

## Control Flow
Enable first maps the requested source type to a CA7D primary CRC selector, programs the physical notifier address, then writes CRC control. Disable clears CRC control and disables the CRC surface address. Generic vblank reporting reads the c37d-style mapped memory layout.

## Dependencies
It depends on `crcc37d.h`, common core/head headers, c97b push helpers, CA7D method definitions, and upper/lower 32-bit address helpers.

## Integration Points
`coreca7d` attaches this backend when debugfs is enabled. The generic CRC context allocator skips CTXDMA creation for Blackwell, matching this physical-address backend.

## Risks
`primary_crc` is assigned only for SOR and SF source types; unsupported source mappings would leave it undefined if passed through. Physical address alignment and target fields must match notifier memory allocation. Reusing c37d notifier layout assumes CA7D writes the same entry format.

## Test/Build Signals
Signals include successful CRC enable/disable on GB202 without CTXDMA handles, valid output/SF CRC values, and no address-related notifier failures or context completion timeouts.
