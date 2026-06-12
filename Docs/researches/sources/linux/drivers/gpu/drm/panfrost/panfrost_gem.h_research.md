# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_gem.h

## Purpose
This header defines Panfrost GEM object and mapping structures plus public GEM APIs used by the driver. It is the shared contract for BO allocation, mapping, shrinking, labels, sync, PRIME import, and debugfs reporting.

## Important APIs/Data Structures
`struct panfrost_gem_object` extends `drm_gem_shmem_object` with imported sg tables for heap chunks, per-MMU mappings, GPU use count, heap resident size, labels, noexec/heap/WB flags, and optional debugfs creator metadata. `struct panfrost_gem_mapping` links a BO to one MMU context and one DRM MM node. The header declares creation, open/close, mapping get/put, mapping teardown, shrinker lifecycle, label, sync, and debugfs functions.

## Control Flow
The header itself does not execute logic, but its structures define object lifetime: GEM open creates mappings, jobs hold mapping refs and increment GPU use counts, close drops mappings, free asserts mappings are gone, and shrinker code tears down active mappings before purging pages.

## Dependencies
It depends on DRM GEM shmem helper and DRM MM. It forward-declares Panfrost device/MMU and per-file structures to limit includes.

## Integration Points
Included by `panfrost_drv.c`, `panfrost_gem.c`, `panfrost_gem_shrinker.c`, `panfrost_job.c`, `panfrost_mmu.c`, and `panfrost_dump.c`. It connects DRM GEM objects to Panfrost's per-process GPU VA model and lazy heap backing.

## Risks
The public structures expose concurrency-sensitive lists, locks, and flags. Any change to mapping lifetime or `gpu_usecount` must be reflected in job and shrinker paths. The label pointer uses const allocation/free semantics, so callers must pass ownership as expected. Heap residency accounting must stay synchronized with MMU fault allocation and object free.

## Test/Build Signals
Signals include successful compilation of all consumers, lockdep-clean mapping open/close/shrinker paths, no WARNs from freeing objects with mappings still attached, and debugfs output matching BO state for imported, exported, purgeable, purged, and labeled objects.
