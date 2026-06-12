# Research: sources/linux/arch/sparc/mm/init_32.c

## Purpose
Performs SPARC32 memory-management initialization: discovering RAM layout, reserving kernel and initrd memory, preparing memblock state, initializing paging via the SRMMU backend, and publishing a few cache-flush and page-protection helpers.

## Important APIs/Data Structures
- Globals: `phys_base`, `pfn_base`, `sp_banks`, `highstart_pfn`, `highend_pfn`, `last_valid_pfn`.
- Initialization entry points: `bootmem_init`, `paging_init`, `arch_mm_preinit`.
- Helpers: `calc_highpages`, `calc_max_low_pfn`, `find_ramdisk`, `taint_real_pages`.
- Exported helpers: `sparc_flush_page_to_ram`, `sparc_flush_folio_to_ram`, and the `DECLARE_VM_GET_PAGE_PROT` protection map.

## Control Flow
- RAM banks from `sp_banks` are walked to populate memblock state, optionally honoring a `cmdline_memory_size` cap.
- `bootmem_init` computes usable low/high memory PFNs, reserves the kernel image and optional initrd, and restricts memblock allocations to low memory for early boot.
- `paging_init` delegates hardware page-table setup to `srmmu_paging_init`, then builds the device tree and CPU/device enumeration.
- `arch_mm_preinit` validates virtual-space layout, allocates a bitmap of valid physical pages, and marks real memory ranges for later address validation.

## Dependencies
- Includes broad kernel MM/initrd/memblock headers plus SPARC section/page/setup/tlb/prom/leon headers.
- Relies on the SRMMU backend via declarations in `mm_32.h`.

## Integration Points
- Forms the architecture boot bridge between discovered physical memory and the SRMMU-specific paging backend.
- Exports flush helpers used elsewhere in SPARC32 MM and DMA paths.
- The protection map feeds generic VMA-to-page-protection translation.

## Risks
- Early-boot memory accounting has many physical/virtual conversions; mistakes can reserve the wrong region or free invalid pages later.
- The valid-address bitmap uses coarse indexing and must match the rest of the architecture's address-validation assumptions.

## Test/Build Signals
- Always built as `init_32.o` for SPARC32.
- Main runtime signals are correct memory size reporting, safe initrd reservation, successful device-tree bring-up after paging init, and sane page-protection translation.
