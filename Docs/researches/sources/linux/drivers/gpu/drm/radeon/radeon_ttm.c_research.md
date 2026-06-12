# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ttm.c

## Purpose
- Implements Radeon integration with the TTM memory manager for VRAM, GTT, system memory, AGP, userptr, eviction, movement, and debugfs memory inspection.
- Provides the `ttm_device_funcs` used by Radeon BO code.
- Handles GPU-accelerated BO moves when possible and falls back to CPU memcpy moves.

## Important APIs/Data Structures
- `radeon_get_rdev()` maps a `ttm_device` back to `struct radeon_device`.
- `radeon_evict_flags()` chooses eviction placements from VRAM or GTT.
- `radeon_bo_move()` and `radeon_move_blit()` implement BO movement, including multihop system-to-VRAM paths through GTT.
- `struct radeon_ttm_tt` extends `struct ttm_tt` with GART offset, userptr address, user mm, user flags, and bound state.
- Userptr helpers include `radeon_ttm_tt_set_userptr()`, `radeon_ttm_tt_has_userptr()`, and `radeon_ttm_tt_is_readonly()`.
- `radeon_ttm_init()`, `radeon_ttm_fini()`, and `radeon_ttm_set_active_vram_size()` manage global TTM state.

## Control Flow
- TTM init initializes the `ttm_device`, VRAM and GTT range managers, active visible VRAM limit, a stolen VGA memory BO, and debugfs files.
- BO move binds TT memory for GTT destinations, waits for the BO, handles null/system transitions, attempts accelerated copy when a copy ring is ready, and falls back to `ttm_bo_move_memcpy()`.
- TT creation chooses AGP TT when active, otherwise allocates `radeon_ttm_tt` and initializes scatter-gather TT with cached/WC/UC caching from BO flags.
- Userptr populate allocates an SG table placeholder; bind pins user pages, validates anonymous-only policy when requested, builds and DMA maps an SG table, then binds pages into the Radeon GART.
- Unpopulate unbinds, unpins user pages or frees TTM pool pages depending on external/userptr state.
- Debugfs read paths expose VRAM through MMIO index/data registers and GTT through the CPU page array.

## Dependencies
- Depends on Linux DMA mapping, get_user_pages, SG table, page, PCI, and debugfs APIs.
- Depends on DRM TTM BO, TT, placement, range manager, PRIME, and resource-manager APIs.
- Depends on Radeon BO, GART, copy, fence, register, and placement helpers from `radeon.h` and `radeon_reg.h`.
- AGP paths are conditional on `CONFIG_AGP`.

## Integration Points
- Called through Radeon BO initialization and all BO reserve/validate/move paths.
- GART binding connects TTM TT pages to chipset-specific `radeon_gart_bind()` and `radeon_gart_unbind()` implementations.
- VM code queries userptr and readonly state through exported helpers in this file.
- Debugfs files `radeon_vram`, `radeon_gtt`, `ttm_page_pool`, `radeon_vram_mm`, and `radeon_gtt_mm` support diagnostics.

## Risks
- Userptr pinning is sensitive to current mm, readonly flags, anonymous-only validation, DMA direction, and dirty/accessed page accounting.
- Accelerated moves depend on copy ring readiness; fallback is correct but slower.
- Visible VRAM restrictions in `radeon_ttm_io_mem_reserve()` can reject mmap of BOs outside the CPU-visible aperture.
- Multihop movement through GTT must be preserved for direct system-to-VRAM moves.
- Debugfs VRAM reads use MMIO index registers and require alignment to 4-byte accesses.

## Test/Build Signals
- Build validates the current TTM API contract, AGP conditionals, and DMA mapping calls.
- Runtime signals include BO allocation and eviction, mmap of visible VRAM, userptr import, GTT binding, move tests, and sane debugfs memory-manager dumps.
