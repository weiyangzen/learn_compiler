# Research: sources/linux/drivers/gpu/drm/xe/xe_dma_buf.c

## Purpose
`xe_dma_buf.c` implements PRIME dma-buf export/import for Xe GEM objects. It handles migration constraints, peer-to-peer attachment policy, scatter-gather mapping, CPU access preparation, and creation of imported Xe BO wrappers.

## Important APIs/data structures
Public APIs are `xe_gem_prime_export()` and `xe_gem_prime_import()`. Internal dma-buf ops include attach/detach, pin/unpin, map/unmap, release, and begin-CPU-access. Import uses `xe_dma_buf_create_obj()` and `dma_buf_dynamic_attach()` with `xe_dma_buf_attach_ops`. KUnit-only `dma_buf_test_params` can override attach behavior.

## Control flow
Export rejects VM-backed BOs, DONTNEED purgeable BOs, and purged BOs, then marks the BO will-need, sets up TTM export, calls DRM PRIME export, and replaces ops with Xe dma-buf ops. Attach disables peer-to-peer if PCI P2P distance is invalid and rejects non-P2P imports when the BO cannot migrate to TT. Pin migrates to TT if any attachment is non-P2P, then pins externally. Mapping builds an SG table from system pages for TT or allocates a VRAM SG table for VRAM resources. Import fast-paths same-device Xe dma-bufs by taking a GEM ref; otherwise it creates a dummy reservation-backed imported BO before dynamic attach so invalidate callbacks always see a valid object.

## Dependencies
The file uses Linux dma-buf/P2PDMA, DRM PRIME/GEM, TTM TT, Xe BO, runtime PM, VRAM manager, VM helpers, and KUnit hooks.

## Integration points
DRM driver PRIME callbacks call the exported APIs. BO migration and pinning integrate with TTM placement. Import move notifications evict the imported BO via `xe_bo_evict()`. Runtime PM refs are held across attachment lifetime.

## Risks
Incorrect P2P handling can expose inaccessible VRAM mappings. Exporting purgeable or purged BOs would create invalid shared buffers. Import must create the object before attach to avoid invalidate races. `xe_dma_buf_begin_cpu_access()` intentionally returns success even if migration fails, so callers may access the current placement.

## Test/build signals
Build signals include dma-buf namespace import and optional KUnit test inclusion. Runtime signals are PRIME export/import success, SG mapping failures (`-EOPNOTSUPP`, `-EBUSY`, `-EINVAL`), and KUnit live dma-buf scenarios.
