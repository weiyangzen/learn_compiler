# Research: sources/linux/include/drm/drm_gem_shmem_helper.h

## Purpose
`drm_gem_shmem_helper.h` defines a shmem-backed GEM object subclass and helper APIs for pageable, mappable GEM buffers.

## Important APIs/Data Structures
`struct drm_gem_shmem_object` embeds a GEM base and stores page table, page use and pin counts, madvise state/list, sg table, kernel virtual address, vmap use count, dirty/accessed-on-put flags, and write-combined mapping flag. APIs initialize/create/release/free, put/pin/unpin pages, vmap/vunmap, mmap, madvise/purge, sg table generation, info printing, object function wrappers, PRIME import, dumb create, no-map import, default driver ops, and KUnit-only direct helpers.

## Control Flow
Drivers allocate shmem GEM objects, pin pages for scanout or export, vmap for CPU access, and unpin/put pages when no longer required. Madvise can mark objects purgeable; purge requires no pins, resident sg table, no dma-buf, and non-imported state. Object func wrappers connect GEM callbacks to shmem behavior.

## Dependencies
It includes filesystem, mm, mutex, DRM file, GEM, ioctl, and PRIME headers. It references dma-buf attachments, dumb-create args, printer, sg tables, VM areas, pages, and `iosys_map`.

## Integration Points
It integrates with GEM core, PRIME sharing, framebuffer helpers, shadow planes, fbdev shmem helpers, mmap, shrinker/purge logic, and KUnit tests.

## Risks
Page and vmap reference counts must be paired. Purgeability depends on madvise, pins, sg table, dma-buf/export, and import state. Imported buffers differ from locally backed shmem objects. Dirty/accessed flags must be set when CPU writes should propagate to backing pages.

## Test/Build Signals
Tests should cover create/free, pin/unpin, vmap/vunmap nesting, mmap, PRIME import, dumb create, madvise/purge state transitions, KUnit helper behavior, and memory-pressure shrink paths.
