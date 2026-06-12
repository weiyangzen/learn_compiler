# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_object.h

## Purpose

This header is the main GEM object API surface for i915. It declares object allocation, lookup, reference, locking, page pinning, mapping, cache-domain, wait, migration, placement, userptr, and utility helpers.

## Important APIs and Data Structures

Key inline APIs include object lookup with RCU/refcounting, `i915_gem_object_get()` and `put()`, reservation locking helpers, readonly/volatile/contiguous/protected predicates, type-flag predicates, tiling helpers, scatterlist/page/DMA lookup wrappers, page pin/unpin helpers, map flush/unpin helpers, and `__start_cpu_write()`.

Declared non-inline APIs include object creation helpers, shmem/phys page operations, cache coherency/PAT helpers, domain transition helpers, display-plane pinning, wait functions, object free/fini functions, migration and placement helpers, and userptr submission helpers.

## Control Flow

The header-provided inline control flow wraps common lock and refcount patterns. `i915_gem_object_lookup()` performs RCU handle lookup and converts it to a stable reference. Lock helpers add objects to a ww context list or record a contended object for deadlock backoff. Pin helpers either increment an existing page pin count or call the slower page-population path. Scatterlist lookup macros enforce type-castability before forwarding to implementations.

## Dependencies

It includes DRM GEM/file/device headers, memory-region definitions, object type definitions, GTT definitions, ww locking, and VMA types. Many declarations depend on UAPI GEM structs and i915 memory-domain constants supplied through included headers.

## Integration Points

Nearly every file in this work item includes this header directly or indirectly. It is the common contract between object backends, execbuffer, mmap, domain transitions, LMEM helpers, frontbuffer tracking, and ioctl implementations.

## Risks

Because many helpers are inline and assume specific lock/refcount state, misuse can compile but fail at runtime through reservation assertions, GEM_BUG_ON checks, or races. Page backing can change for evictable dgfx objects, so callers must respect the locked-or-pinned requirement documented by implementation functions. `__start_cpu_write()` changes domain and dirty state and should only be used in coherent domain-transition contexts.

## Test and Build Signals

Compile coverage is broad because this header is central. Runtime validation comes from object lifetime tests, lockdep with ww deadlock paths, mmap and execbuffer tests, userptr tests, migration tests, coherency tests, and display scanout tests.
