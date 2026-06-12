# Research: sources/linux/mm/Kconfig.debug

## Purpose

`mm/Kconfig.debug` defines memory-management debugging, hardening, and diagnostic configuration options. It covers page extension metadata, debug page allocation, SLUB debugging, page owner tracking, page-table checks, page poisoning, kmemleak, W+X mapping checks, pagetable dumps, and per-VMA lock statistics.

## Important APIs and Data Structures

- Page debugging symbols include `PAGE_EXTENSION`, `DEBUG_PAGEALLOC`, `DEBUG_PAGEALLOC_ENABLE_DEFAULT`, `PAGE_OWNER`, `PAGE_TABLE_CHECK`, `PAGE_TABLE_CHECK_ENFORCED`, `PAGE_POISONING`, and `DEBUG_PAGE_REF`.
- Slab and RCU-related diagnostics include `SLUB_DEBUG`, `SLUB_DEBUG_ON`, and `SLUB_RCU_DEBUG`.
- Mapping/security diagnostics include `DEBUG_RODATA_TEST`, `ARCH_HAS_DEBUG_WX`, `DEBUG_WX`, `ARCH_HAS_PTDUMP`, `PTDUMP`, and `PTDUMP_DEBUGFS`.
- Kmemleak symbols include `HAVE_DEBUG_KMEMLEAK`, `DEBUG_KMEMLEAK`, `DEBUG_KMEMLEAK_MEM_POOL_SIZE`, `DEBUG_KMEMLEAK_DEFAULT_OFF`, `DEBUG_KMEMLEAK_AUTO_SCAN`, and `DEBUG_KMEMLEAK_VERBOSE`.
- `PER_VMA_LOCK_STATS` enables counters for per-VMA-lock page-fault paths.

## Control Flow

Kconfig evaluates debug dependencies and selections after core MM feature symbols are available. Enabling a debug option often selects support infrastructure such as `DEBUG_FS`, `STACKTRACE`, `STACKDEPOT`, `PAGE_EXTENSION`, `PTDUMP`, or `CRC32`, and may establish boot-time defaults later controlled by kernel parameters.

## Dependencies

The file depends on global debug symbols (`DEBUG_KERNEL`, `DEBUG_FS`, `KASAN`, `TRACEPOINTS`, `STRICT_KERNEL_RWX`, `MMU`), architecture capability symbols (`ARCH_SUPPORTS_DEBUG_PAGEALLOC`, `ARCH_SUPPORTS_PAGE_TABLE_CHECK`, `ARCH_HAS_PTDUMP`, `ARCH_HAS_DEBUG_WX`), and MM symbols such as `SLUB_TINY`, `PER_VMA_LOCK`, and `EXCLUSIVE_SYSTEM_RAM`.

## Integration Points

These symbols drive object selection in `mm/Makefile` for files such as `page_owner.o`, `page_table_check.o`, `page_poison.o`, `debug_page_alloc.o`, `debug_page_ref.o`, `rodata_test.o`, and `kmemleak.o`. They also affect instrumentation and diagnostics in allocator, page-table, and leak-detection code.

## Risks

Debug features can materially change allocator behavior, memory overhead, boot-time mappings, and performance. Some options are deliberately unsuitable as security boundaries, such as `SLUB_RCU_DEBUG` and `DEBUG_WX` warnings. Dependency mistakes can create impossible debug combinations, especially with hibernation, architecture page-table support, and KASAN.

## Test and Build Signals

Build signals include successful debug and non-debug kernel configs across supported architectures. Runtime signals include expected boot warnings or reports for page allocation checks, W+X mapping scans, kmemleak debugfs files, page-owner data, page-table check failures, and per-VMA-lock counters in `/proc/vmstat` when enabled.
