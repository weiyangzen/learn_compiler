# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_gem.c

## Purpose
Implements GEM object allocation, PRIME import/export helpers, mmap/vmap support, and cleanup for Xen DRM display buffers.

## Important APIs/Data Structures
`struct xen_gem_object` extends `drm_gem_object` with page arrays, backend-allocation state, and imported SG table tracking. Public APIs create GEM objects, return pages, build SG tables, import SG tables, vmap/vunmap objects, and free unlocked GEM state.

## Control Flow
`gem_create()` rounds size to pages, creates a GEM object, and either allocates normal GEM pages or Xen unpopulated pages for backend-allocated buffers. PRIME import converts an SG table to pages and creates a backend display buffer. Freeing releases PRIME imports, unpopulated pages, or GEM pages based on object origin. mmap maps all pages into the VMA immediately.

## Dependencies
The file depends on DRM GEM/PRIME helpers, shmem/vmalloc, Xen balloon/unpopulated page APIs, and frontend dbuf creation in the core source.

## Integration Points
The main DRM driver calls this module from dumb-buffer creation and PRIME import. KMS framebuffer creation later attaches these display buffers to backend framebuffers.

## Risks
Several error paths return without fully undoing intermediate allocation in imported-buffer creation if page-array or backend creation fails after object allocation. Backend allocation depends on grant mapping into unpopulated pages, making page ownership and cleanup ordering important.

## Test/Build Signals
Build requires DRM PRIME and Xen balloon support. Runtime signs include successful dumb buffer allocation, PRIME import, mmap/vmap behavior, and clean buffer destruction during unplug.
