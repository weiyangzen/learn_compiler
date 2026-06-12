# Research: sources/linux/mm/execmem.c

## Purpose

`execmem.c` implements allocation and freeing of executable kernel memory ranges, including module text/data defaults and optional read-only-executable cache support. It centralizes architecture-provided executable-memory layout policy, falls back to vmalloc defaults when no architecture setup exists, and provides helpers for writable staging and ROX restoration.

## Important APIs/Data Structures

- `struct execmem_info *execmem_info` stores the active executable memory policy after initialization.
- `default_execmem_info` provides a VMALLOC range with `PAGE_KERNEL_EXEC` and alignment 1 if the architecture does not override setup.
- `execmem_vmalloc()` allocates from a requested `execmem_range`, with fallback range support and optional KASAN module shadow allocation.
- `execmem_vmap()` reserves a VM area for `EXECMEM_MODULE_DATA`.
- `struct execmem_cache` exists when `CONFIG_ARCH_HAS_EXECMEM_ROX` is enabled and tracks busy and free ROX areas in two maple trees plus a delayed-free count.
- `execmem_alloc()`, `execmem_alloc_rw()`, `execmem_free()`, `execmem_restore_rox()`, and `execmem_is_rox()` are the main external behaviors in this file.
- `execmem_arch_setup()` is a weak hook for architectures to provide customized ranges and flags.

## Control Flow

Initialization calls `execmem_arch_setup()`, installs defaults when needed, validates the default range, clears unsupported ROX-cache flags on architectures without ROX support, and fills missing type-specific ranges from `EXECMEM_DEFAULT`. Depending on `CONFIG_ARCH_WANTS_EXECMEM_LATE`, this runs either through `core_initcall()` or explicit `execmem_init()`.

For normal allocation, `execmem_alloc()` page-aligns the size, chooses either the ROX cache or `execmem_vmalloc()`, and returns a KASAN-reset pointer. `execmem_alloc_rw()` allocates executable memory and temporarily makes it writable/non-executable through `execmem_force_rw()`. Freeing warns in interrupt context, then either returns the region to the ROX cache or calls `vfree()`.

When ROX caching is enabled, cache allocation first searches a free maple-tree range; on miss it vmallocs a PMD-rounded region when possible, fills it with trapping instructions, sets it ROX, inserts it into the free tree, and carves out the requested size into the busy tree. Freeing tries to make the area writable, refill trapping instructions, restore ROX, merge it back into free areas, and later clean PMD-aligned free areas by restoring direct-map validity and `vfree()`ing them. If the fast free path cannot allocate metadata, the busy entry is marked pending and retried by delayed work.

## Dependencies

The implementation depends on vmalloc/vmap internals, `struct execmem_range` definitions, maple tree range storage, set-memory permission APIs, architecture direct-map validity hooks, module KASAN shadow handling, text-patching trapping-instruction helpers, workqueues, mutexes, and TLB/cache permission semantics.

## Integration Points

Executable kernel users such as module loading and text patching allocate through this layer according to `enum execmem_type`. Architecture code can override range placement, fallback ranges, alignment, protections, and flags through `execmem_arch_setup()`. KASAN and direct-map permission code integrate here to keep executable allocations instrumented and protected.

## Risks

Permission transitions are the main risk: memory may need to move between writable, non-executable, read-only, executable, and direct-map-invalid states without exposing stale executable contents. Maple tree metadata allocation failures on free require pending retry logic; bugs there can leak executable memory or leave stale entries. ROX cache pointers use `PENDING_FREE_MASK`, so alignment assumptions tied to `PAGE_SHIFT` are important. `execmem_free()` cannot safely handle interrupt context for read-only vmalloc memory, hence the explicit warning.

## Test/Build Signals

Build behavior differs substantially with `CONFIG_MMU`, `CONFIG_ARCH_HAS_EXECMEM_ROX`, and `CONFIG_ARCH_WANTS_EXECMEM_LATE`. Runtime signals include ratelimited allocation warnings, critical validation messages for invalid ranges, one-time warnings when ROX cache flags are unsupported, and permission-setting failures returning `NULL` or leaking into delayed retry behavior.
