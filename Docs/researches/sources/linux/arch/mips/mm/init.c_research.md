# Research: sources/linux/arch/mips/mm/init.c

## Purpose
This file performs the broad MIPS memory-management bring-up work: zero-page setup, temporary coherent mappings, MAAR programming, zone/highmem initialization, init-memory release, percpu-area setup, and a few architecture export tables.

## Important APIs/Data Structures
Important APIs and data structures include `arch_setup_zero_pages()`, `kmap_coherent()`, `kmap_noncoherent()`, `kunmap_coherent()`, `copy_user_highpage()`, `copy_to_user_page()`, `copy_from_user_page()`, `fixrange_init()`, `maar_init()`, `arch_zone_limits_init()`, `arch_mm_preinit()`, `free_init_pages()`, `free_initmem()`, `setup_per_cpu_areas()`, and the exported tables `swapper_pg_dir`, `invalid_pmd_table`, and `invalid_pte_table`.

## Control Flow
Initialization allocates the appropriately colored zero-page set, builds temporary fixed-TLB mappings for coherent page aliases, configures MAAR speculation windows from RAM layout, constrains zone limits and highmem, and records KSEG0 for crash dumps on 64-bit systems. Later helpers release init memory, set up embedded percpu areas, and expose the boot-time page-table anchors required by low-level TLB code. The `copy_*_user_page` helpers also bridge alias-aware page copying with cache maintenance for executable mappings.

## Dependencies
It depends on memblock, highmem, TLB/CP0 helpers, cache-flush hooks, page-table macros, percpu allocator support, and a wide range of MIPS platform configuration headers. Visible compile-time dependencies include `<linux/bug.h>`, `<linux/init.h>`, `<linux/export.h>`, `<linux/signal.h>`, `<linux/sched.h>`, `<linux/smp.h>`, `<linux/kernel.h>`, `<linux/errno.h>`, ....

## Integration Points
This file integrates with almost every other MIPS MM component: cache alias handling from `cache.c`, TLB and MMID state, highmem fixmap setup, memblock discovery, execmem setup, and the generic Linux early-memory and percpu allocators.

## Risks
The risks are broad because this file manipulates wired TLB entries, CP0 MMID state, and early boot memory structures. In particular, the temporary `kmap` path must preserve interrupt/preemption invariants exactly, and MAAR recording/replay must remain aligned with platform RAM layout or speculation control becomes inconsistent across CPUs.

## Test/Build Signals
Build signals are successful early-boot linkage and exported symbol resolution for page tables and copy helpers. Runtime signals include sane boot logs for MAAR setup and memory zoning, correct user-page copying on alias-prone systems, and successful release of init memory.
