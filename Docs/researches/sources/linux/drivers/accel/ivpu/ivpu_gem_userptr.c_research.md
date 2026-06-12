# Research: sources/linux/drivers/accel/ivpu/ivpu_gem_userptr.c

## Purpose
Implements the userptr BO path by pinning user pages, wrapping them in an exported dma-buf, importing that dma-buf back into the IVPU GEM layer, and exposing the result through an ioctl.

## Important APIs/Data Structures
- dma-buf ops: `ivpu_gem_userptr_dmabuf_map`, `ivpu_gem_userptr_dmabuf_unmap`, and `ivpu_gem_userptr_dmabuf_release`.
- `ivpu_create_userptr_dmabuf` pins pages with `pin_user_pages_fast`, creates an `sg_table`, and exports it as a dma-buf.
- `ivpu_bo_create_from_userptr` imports the dma-buf through `ivpu_gem_prime_import`.
- `ivpu_bo_create_from_userptr_ioctl` validates flags, alignment, access permissions, and then creates a GEM handle for the imported BO.

## Control Flow
The userptr path is:
1. Validate ioctl flags, nonzero size/pointer, page alignment, and `access_ok`.
2. Pin user pages long-term, optionally with write access depending on read-only flags.
3. Build an SG table and export it as a private dma-buf.
4. Import that dma-buf into the IVPU GEM backend.
5. Create a user-visible GEM handle and return the assigned VPU address.
6. On release, unpin pages and destroy SG state.

## Dependencies
- Uses Linux dma-buf, GUP, memory-management, scatterlist, capability, and DRM GEM interfaces.
- Depends on `ivpu_gem_prime_import` from `ivpu_gem.c`.

## Integration Points
- Extends the standard BO ioctl surface declared in `ivpu_gem.h`.
- Reuses the same MMU binding and handle-management machinery as other GEM objects after import.

## Risks
- Long-term page pinning is inherently sensitive and can affect system memory management.
- Userptr correctness depends on alignment, access validation, and page lifetime discipline.
- The import-via-dma-buf design is elegant but adds extra ownership transitions that must be kept balanced.

## Test/Build Signals
- Build signal is successful linkage with dma-buf and GEM support.
- Runtime signals are successful creation of userptr BOs, correct VPU addressing, and proper page unpin on BO destruction.
