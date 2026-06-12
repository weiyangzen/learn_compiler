# Research: sources/linux/mm/kasan/generic.c

## Purpose
`generic.c` implements core Generic KASAN behavior: shadow-byte access checks, compiler-emitted ASan entry points, global and stack/alloca poisoning, slab metadata layout, and alloc/free stack metadata management.

## Important APIs and Data Structures
Key public/runtime functions include `kasan_init_generic()`, `kasan_check_range()`, `kasan_byte_accessible()`, `kasan_cache_shrink()`, `kasan_cache_shutdown()`, `__asan_register_globals()`, `__asan_load*()`, `__asan_store*()`, `__asan_alloca_poison()`, `__asan_allocas_unpoison()`, `__asan_set_shadow_*()`, `kasan_cache_create()`, `kasan_get_alloc_meta()`, `kasan_get_free_meta()`, `kasan_metadata_size()`, `kasan_record_aux_stack()`, `kasan_save_alloc_info()`, and `kasan_save_free_info()`. Important data contracts are `struct kasan_global`, `struct kasan_alloc_meta`, and `struct kasan_free_meta` from `kasan.h`.

## Control Flow
Compiler instrumentation calls the exported `__asan_load*` and `__asan_store*` functions. These inline into `check_region_inline()`, which rejects disabled KASAN, zero size, wraparound, missing metadata, or poisoned shadow bytes and then calls `kasan_report()` on failure. Shadow scanning is optimized for constant sizes 1, 2, 4, 8, and 16, with a generic nonzero scan for dynamic sizes. Cache creation expands object size for alloc/free metadata and adaptive redzones. Allocation/free stack metadata is saved in per-object redzones or object storage depending on cache flags and object size.

## Dependencies
The file depends on KASAN internals, stack depot, slab internals, vmalloc, KFENCE, kmemleak, and compiler ABI expectations for ASan globals, stack redzones, shadow values, and alloca callbacks. It also depends on quarantine removal for cache shrink and shutdown.

## Integration Points
Generic KASAN reports are produced through shared reporting code. SLUB calls `kasan_cache_create()` while creating caches, and allocator hooks in `common.c` call metadata helpers here. Compiler-generated instrumentation and modules use the exported `__asan_*` symbols.

## Risks
Shadow encoding is ABI-sensitive; changing redzone byte values, `struct kasan_global`, or compiler callback signatures breaks compiler/runtime compatibility. Metadata placement must avoid overlapping SLUB debug metadata, constructor-preserved object contents, and `SLAB_TYPESAFE_BY_RCU` reuse. `kasan_byte_accessible()` and range scanning must be precise enough to avoid both missed out-of-bounds and false reports.

## Test and Build Signals
This file is built only with `CONFIG_KASAN_GENERIC`. KUnit coverage includes generic-only global, stack, alloca, bitops, byte-precision kmalloc, memintrinsic, double-free, invalid-free, quarantine, and metadata tests. Compiler linkage to `__asan_*` exports is a build-time signal.
