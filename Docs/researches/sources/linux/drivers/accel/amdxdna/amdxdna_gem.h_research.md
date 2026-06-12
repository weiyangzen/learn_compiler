# Research: sources/linux/drivers/accel/amdxdna/amdxdna_gem.h

## Purpose
- Declares the AMD XDNA GEM object layout and the helper APIs used by submission, query, HMM, and IOMMU code.

## Important APIs/Data Structures
- Core structures: `struct amdxdna_umap`, `struct amdxdna_mem`, `struct amdxdna_gem_obj`.
- Access helpers: `to_xdna_obj()`, `amdxdna_gem_uva()`, `amdxdna_gem_dev_addr()`, `amdxdna_obj_dma_addr()`, `amdxdna_dev_bo_offset()`.
- Lookup and lifetime: `amdxdna_gem_get_obj()`, `amdxdna_gem_put_obj()`, `amdxdna_umap_put()`.
- Exported operations include creation callbacks, prime import, pin or unpin, and BO-related IOCTL helpers.

## Control Flow
- The header is structural rather than executable, but it defines which fields track CPU mappings, device addresses, HMM state, import attachments, per-client ownership, and device-heap suballocation state.
- Inline helpers encode the address-selection rules later used in command submission and device mapping.

## Dependencies
- Depends on DRM GEM shmem types and is included by the AMD XDNA context, PCI, HMM, IOMMU, and user-buffer code.

## Integration Points
- Serves as the shared buffer-object contract between generic GEM handling and AIE2 execution or invalidation backends.
- Its `amdxdna_gem_obj` fields are read directly from context submission code and device query or sync paths.

## Risks
- The object carries mixed ownership state for imported and native buffers; misuse of fields like `attach`, `dma_buf`, or `client` can create hard-to-debug lifetime bugs.
- Inline address helpers are part of the semantic contract for device memory addressing, so subtle edits have broad impact.

## Test/Build Signals
- Build signals: consistent struct-field use across all AMD XDNA source files.
- Runtime signals: correct BO lookup, address reporting, and stable unmap or notifier teardown paths.
