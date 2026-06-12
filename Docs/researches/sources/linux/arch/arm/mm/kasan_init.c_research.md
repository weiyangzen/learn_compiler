# Research: sources/linux/arch/arm/mm/kasan_init.c

## Purpose
- Initializes the ARM KASAN shadow memory layout, early shadow mappings, and final swap to fully instrumented page tables.

## Important APIs/Data Structures
- Temporary tables `tmp_pgd_table` and `tmp_pmd_table`.
- Population helpers `kasan_pgd_populate`, `kasan_pmd_populate`, `kasan_pte_populate`, `clear_pgds`, and `create_mapping`.
- Entry points `kasan_early_init` and `kasan_init`.

## Control Flow
- `kasan_early_init` creates enough shadow mapping to support early boot accesses before the final page tables exist.
- Later, `kasan_init` allocates permanent shadow backing from memblock, clears conflicting PGD slots, maps shadow for the full instrumented address space and all RAM ranges, and then switches the CPU to the updated page tables.
- The mapping helpers descend through page-table levels allocating entries as needed, with special handling for early temporary tables versus final permanent mappings.

## Dependencies
- Depends on generic KASAN APIs, memblock, pgtable helpers, ARM page allocation/procinfo setup, and local `mm.h`.
- Uses machine mapping and highmem/page layout headers to cover the correct virtual ranges.

## Integration Points
- Runs during early ARM memory setup and must interoperate with the page tables established by `mmu.c` and reserved memory from `init.c`.
- Provides the shadow infrastructure required by all later KASAN-instrumented kernel code.

## Risks
- KASAN page-table setup is early-boot critical: a wrong shadow range or missing PGD clear can break the kernel before normal diagnostics are available.
- Because it rewires active page tables, ordering relative to CPU page-table switch code matters.

## Test/Build Signals
- Build/runtime gating depends on `CONFIG_KASAN` and related VMALLOC shadow support.
- Boot failures, shadow access faults, or malformed KASAN reports are the main runtime signals.
