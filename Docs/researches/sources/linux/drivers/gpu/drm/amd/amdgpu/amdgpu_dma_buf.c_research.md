# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.c

## Purpose
`amdgpu_dma_buf.c` implements AMDGPU PRIME DMA-buf export/import and attachment behavior. It manages BO pinning, placement, scatter-gather mappings, CPU access migration, VM invalidation for moved imports, self-import fast paths, and XGMI peer accessibility checks.

## Important APIs and Data Structures
- Public exports are `amdgpu_dmabuf_ops`, `amdgpu_gem_prime_export()`, `amdgpu_gem_prime_import()`, and `amdgpu_dmabuf_is_xgmi_accessible()`.
- Local `amdgpu_dma_buf_attach_ops` enables dynamic attachment with `.allow_peer2peer = true` and `.invalidate_mappings = amdgpu_dma_buf_move_notify`.
- Core callbacks implement DMA-buf operations: attach, pin, unpin, map, unmap, begin CPU access, vmap, and vunmap.
- Uses `struct amdgpu_bo`, `struct drm_gem_object`, `struct dma_buf`, `struct dma_buf_attachment`, `struct sg_table`, `struct ttm_operation_ctx`, DMA reservation objects, and VM BO base lists.

## Control Flow
- Export rejects userptr-backed BOs and `VM_ALWAYS_VALID` BOs, prepares the TTM BO for export with `ttm_bo_setup_export()`, calls `drm_gem_prime_export()`, then replaces the ops with `amdgpu_dmabuf_ops`.
- Attach determines whether the importer is AMDGPU, disables P2P for GFX12 DCC VRAM surfaces or unreachable PCI P2P paths, locks the BO reservation, and marks shared VM state.
- Pin chooses VRAM only when all attachments can do peer-to-peer and otherwise removes VRAM from allowed domains; it then pins in the selected domains.
- Map validates/migrates the BO into GTT or VRAM if not already pinned, then creates and DMA-maps an SG table for TT memory, VRAM, or MMIO remap resources.
- Begin CPU access migrates readable buffers to GTT when the display domain policy permits it.
- Import reuses the original GEM object on same-device AMDGPU self-import; otherwise it creates an SG BO and dynamically attaches with AMDGPU attach ops.
- Move notification invalidates imported VM mappings, validates the BO into an empty placement, then walks VM BO bases to clear freed entries and handle moved mappings.

## Dependencies
- Depends on DRM PRIME/GEM helpers, Linux DMA-buf, DMA reservation, SG/DMA mapping APIs, TTM, PCI P2P DMA, and dma-fence array headers.
- Depends on AMDGPU BO, GEM, VM, TTM, display domain policy, VRAM manager, MMIO remap, and XGMI helpers.
- Relies on reservation locks for correctness around pinning, movement, and VM invalidation.

## Integration Points
- DRM driver PRIME callbacks use `amdgpu_gem_prime_export()` and `amdgpu_gem_prime_import()`.
- Display code influences CPU access migration through `amdgpu_display_supported_domains()`.
- VM code receives invalidations through `amdgpu_vm_bo_invalidate()`, `amdgpu_vm_clear_freed()`, and `amdgpu_vm_handle_moved()`.
- XGMI hive topology affects whether VRAM can be shared directly between AMDGPU devices.

## Risks
- Peer-to-peer policy is subtle: GFX12 DCC, PCI P2P distance, XGMI accessibility, and attachment capabilities all affect whether VRAM mapping is legal.
- Mapping and unmapping must distinguish TT, VRAM, and MMIO remap SG tables; using the wrong free/unmap path can corrupt DMA mappings.
- Move notification has explicit FIXME/TODO notes around VM list initialization and page-table updates without locks, indicating concurrency-sensitive areas.
- Import/export restrictions are security and stability boundaries for userptr and always-valid VM BOs.
- CPU access migration changes placement and must not disturb pinned or unsupported-domain objects.

## Test and Build Signals
- Build requires DMA-buf, DRM PRIME, TTM, PCI P2P, XGMI, and AMDGPU VM symbols.
- Runtime signals include successful PRIME export/import, correct same-device self-import refcount behavior, valid SG mappings for GTT/VRAM/MMIO remap resources, and no VM invalidation errors on moved imports.
- Hardware tests should cover AMD-to-AMD XGMI sharing, non-AMDGPU importers, P2P-capable and non-P2P-capable devices, GFX12 DCC buffers, CPU read access to exported buffers, and vmap/vunmap pin balancing.
