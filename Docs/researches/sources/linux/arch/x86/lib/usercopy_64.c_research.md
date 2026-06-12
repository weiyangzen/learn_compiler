# Research: sources/linux/arch/x86/lib/usercopy_64.c

## Purpose
Provides 64-bit x86 helpers for copying data with cache-flush semantics, primarily for persistent memory and uncached/non-temporal writeback flows.

## Important APIs/Data Structures
When `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE` is enabled, the file exports `arch_wb_cache_pmem()`, `copy_user_flushcache()`, and `__memcpy_flushcache()`. The core internal helper is `clean_cache_range()`, which issues `clwb` over a cacheline-rounded range.

## Control Flow
`arch_wb_cache_pmem()` is a thin wrapper around `clean_cache_range()`. `copy_user_flushcache()` opens a masked user-access window, performs `copy_to_nontemporal()`, then explicitly flushes edge regions if alignment or size caused cached stores. `__memcpy_flushcache()` handles kernel-memory copies by aligning the destination, using `movnti` loops for bulk transfer, and flushing/cached-copying the unaligned tail.

## Dependencies
Depends on boot CPU cacheline sizing, non-temporal copy primitives, `clwb`, and libnvdimm-facing contracts. It also uses highmem/libnvdimm includes and x86 alignment macros.

## Integration Points
This file bridges generic persistent-memory code to x86-specific writeback behavior. The exported symbols are intended for pmem and DAX-like flows that need durability-oriented cache management, not ordinary memcpy.

## Risks
Correctness depends on cacheline alignment rules and the exact guarantees of non-temporal stores plus explicit flushes. Missing a head/tail flush on unaligned transfers could leave supposedly persistent data resident only in cache.

## Test/Build Signals
No dedicated tests are embedded. The main build signal is the `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE` guard and the GPL exports used by pmem subsystems.
