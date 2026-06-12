# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gem.h

## Purpose
This header defines Etnaviv GEM object, VRAM mapping, userptr, and submit data structures plus cross-file GEM helper declarations.

## Important APIs/Data Structures
`struct etnaviv_gem_userptr` stores user address, owning mm, and read-only state. `struct etnaviv_vram_mapping` links one GEM object to an IOMMU context, DRM MM node, use count, and GPU IOVA. `struct etnaviv_gem_object` embeds `drm_gem_object` and tracks ops, lock, GPU-visible size, flags, GEM list membership, active count, pages, SG table, vmap address, mappings, cache prep state, and userptr metadata. `struct etnaviv_gem_submit_bo` and `struct etnaviv_gem_submit` describe submit-time BOs, mappings, scheduler job, fences, command buffer, process, pipe state, perfmon requests, and flexible BO array.

## Control Flow
The header provides `to_etnaviv_bo` and `is_active` inline helpers. Submit objects are created per submit ioctl and later released through `etnaviv_submit_put`. Mapping helper declarations support acquire/release flows around GPU submission.

## Dependencies
The header depends on Linux DMA reservation definitions, Etnaviv command-buffer and driver headers, DRM scheduler types through `etnaviv_drv.h`, and local MMU types by forward declaration.

## Integration Points
GEM implementation, PRIME import/export, submit handling, GPU scheduling, MMU mapping, dump generation, and debugfs all share these structures. The flexible-array submit layout is central to allocation sizing in submit code.

## Risks
Structure fields encode ownership and locking assumptions that are not enforced by types. `gpu_active` must match scheduler/fence lifetime, mapping `use` must be balanced, and the flexible-array member must remain last as the comment requires. Changing fields can affect core dump, submit, and debugfs assumptions.

## Test/Build Signals
Build signals include consistent declarations across GEM, PRIME, dump, submit, and GPU files. Runtime signals include balanced submit refs, correct BO mapping lists, valid active-count transitions, and no flexible-array allocation overflow.
