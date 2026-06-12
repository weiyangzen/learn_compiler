# Research: sources/linux/samples/kmemleak/kmemleak-test.c

## Purpose

Kmemleak sample module that intentionally creates leaked allocations for detector testing.

## Important APIs and Data Structures

Uses `kmalloc`, `kzalloc`, `vmalloc`, optional `kmem_cache_alloc(files_cachep)`, per-CPU storage, `__alloc_percpu()`, lists, and module init/exit.

## Control Flow

Init logs and intentionally loses references to several kmalloc/vmalloc objects, allocates list nodes that remain reachable until exit, allocates per-CPU pointers, and allocates a percpu block. Exit removes list links without freeing node memory, making them orphaned too.

## Dependencies

Depends on slab/vmalloc/percpu allocators, kmemleak instrumentation, list APIs, and optionally non-module files cache access.

## Integration Points

Built with `CONFIG_SAMPLE_KMEMLEAK`; after loading/unloading, users can trigger kmemleak scans to verify leak detection.

## Risks

The module deliberately leaks memory; repeated loading consumes memory; printed raw pointers are for diagnostics; it is not suitable outside test environments.

## Test and Build Signals

Build with kmemleak sample and kmemleak enabled. Runtime signals are allocation logs and kmemleak reports for orphaned objects after scan/unload.
