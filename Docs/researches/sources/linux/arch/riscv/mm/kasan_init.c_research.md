# Research: sources/linux/arch/riscv/mm/kasan_init.c

## Purpose
This file brings up RISC-V KASAN shadow mappings during very early boot and then replaces the temporary early-shadow setup with the final shadow layout used by the running kernel. It handles the awkward part of making the shadow region appear at a fixed virtual address across Sv39, Sv48, and Sv57 page-table modes.

## Important APIs/Data Structures
`tmp_pg_dir`, `tmp_p4d`, and `tmp_pud` provide temporary top-level tables used while tearing down the early mapping in `kasan_init()`. The `kasan_populate_*()` family allocates real shadow backing pages with `memblock_alloc_or_panic()` or `memblock_phys_alloc()` and installs them with `set_pte()`, `set_pmd()`, `set_pud()`, `set_p4d()`, and `set_pgd()`. The `kasan_early_populate_*()` and `kasan_early_clear_*()` helpers work against the statically prepared `kasan_early_shadow_*` tables and use `pt_ops` when the normal linear mapping cannot yet be trusted.

## Control Flow
`kasan_early_init()` seeds the fixed early shadow page/tables, maps the full shadow interval into `early_pg_dir`, and flushes local TLB state. `kasan_swapper_init()` mirrors that early population into `swapper_pg_dir`. Later, `kasan_init()` copies top-level entries into temporary tables, switches `satp` to that temporary mapping, clears the early shadow coverage, repopulates shadow for fixmap/vmalloc/modules and all memblock linear ranges, then populates kernel image shadow. It finally restores `swapper_pg_dir`, flushes again, and calls `kasan_init_generic()`. The regular `kasan_populate_*()` path prefers large mappings when alignment and allocation allow it, otherwise it descends to lower levels.

## Dependencies
The file depends on generic KASAN constants and helpers from `<linux/kasan.h>`, early allocator state from `<linux/memblock.h>`, RISC-V page-table primitives from `<linux/pgtable.h>` and `<asm/pgalloc.h>`, and RISC-V MMU/TLB helpers such as `csr_write(CSR_SATP, ...)` and `local_flush_tlb_all()`. It also depends on global architecture state like `pgtable_l4_enabled`, `pgtable_l5_enabled`, `satp_mode`, `early_pg_dir`, and `swapper_pg_dir`.

## Integration Points
This is architecture glue between generic KASAN startup and RISC-V boot MMU setup. It integrates with vmalloc/module address-space layout, memblock-discovered RAM ranges, fixmap, and the architecture page-table abstraction in `pt_ops`. `kasan_populate_early_vm_area_shadow()` is the explicit hook for early vmalloc shadow extension when `CONFIG_KASAN_VMALLOC` is enabled.

## Risks
The file is full of boot-time assumptions that are hard to recover from if wrong: page-table level checks, temporary addressability, and alignment-sensitive large mappings. Several helper paths deliberately `BUG()` if the expected early layout is not exact. Mistakes here can corrupt the kernel shadow, leave stale early aliases behind, or install unusable mappings before the normal linear map exists.

## Test/Build Signals
The code is gated by KASAN-related configuration, with separate behavior for `CONFIG_KASAN_VMALLOC`. It contains `BUILD_BUG_ON()` validation for the shadow offset formula and uses boot-only annotations like `__init`. Observable runtime signals are limited to early boot success or catastrophic faults, so coverage usually comes indirectly from KASAN boot tests and general RISC-V boot validation across different page-table modes.
