# Research: sources/linux/arch/arm64/mm/init.c

## Purpose
This file performs ARM64 memory bring-up after early boot discovery. It shapes the usable physical memory window, initializes zones and DMA limits, reserves special regions such as crashkernel and initrd, sets up early allocator assumptions, and defines executable-memory placement constraints for modules and other dynamic code users.

## Important APIs/Data Structures
- Global state: `memstart_addr`, `arm64_dma_phys_limit`, `memory_limit`, `page_alloc_available`.
- `arch_zone_limits_init()` and `dma_limits_init()` derive zone PFN boundaries and DMA reachability limits.
- `arm64_memblock_init()` trims memblock memory, aligns the linear map base, restores mandatory regions, and reserves kernel/initrd memory.
- `bootmem_init()`, `arch_mm_preinit()`, `mem_init()`, `free_initmem()` drive later phases of memory initialization.
- `pfn_is_map_memory()` is exported and reused by mapping code such as `ioremap` and `/dev/mem`.
- `execmem_arch_setup()` and `module_init_limits()` build `struct execmem_info` for module, BPF, and kprobes executable allocations.

## Control Flow
- `early_mem()` parses `mem=` and constrains later memblock processing.
- `arm64_memblock_init()` is the core early pass: cap unsupported physical addresses, choose and align `memstart_addr`, clip memory outside the linear map, re-add critical kernel and initrd ranges, and reserve those regions.
- `bootmem_init()` converts memblock results into PFN state, reserves DMA-contiguous memory, crashkernel memory, and performs NUMA/hypervisor setup.
- `arch_mm_preinit()` decides whether SWIOTLB is needed, applies build-time sanity checks, and adjusts overcommit for extremely small systems.
- `mem_init()` marks page allocation as available and updates SWIOTLB mappings.
- `free_initmem()` frees and unmaps the init section after boot.
- Under `CONFIG_EXECMEM`, executable allocation ranges are computed around the randomized or fixed kernel image so relocation limits remain satisfiable.

## Dependencies
- Heavy use of memblock, NUMA, DMA, SWIOTLB, crash dump, initrd, KVM, EFI/DT/ACPI, and execmem subsystems.
- ARM64 address-space layout and section symbols from `<asm/memory.h>`, `<asm/sections.h>`, `<asm/kernel-pgtable.h>`.
- Firmware DMA information via `acpi_iort_dma_get_max_cpu_address()` and `of_dma_get_max_cpu_address(NULL)`.

## Integration Points
- Exports `memstart_addr` and `pfn_is_map_memory()` for the broader ARM64 MM stack.
- Supplies derived limits used by zone initialization, linear mapping, DMA APIs, and ioremap safety checks.
- Connects generic executable-memory management to ARM64 relocation windows through `execmem_arch_setup()`.
- Coordinates with KVM, realms, Xen SWIOTLB, and crashkernel reservation paths.

## Risks
- A bad `memstart_addr` choice can make the linear map too small or misaligned for sparsemem/vmemmap expectations.
- Initrd accessibility depends on bootloader placement relative to the kernel; this file explicitly warns and disables initrd if the linear map cannot cover it.
- DMA-zone selection combines firmware constraints with legacy low-memory expectations; mistakes here can cause device DMA failures rather than immediate boot failure.
- Execmem range sizing is relocation-sensitive, so changes near module placement can break module/BPF/JIT loading on large randomized kernels.

## Test/Build Signals
- Uses multiple `BUILD_BUG_ON()` checks for page-table derivation and module layout assumptions.
- `early_param("mem", early_mem)` and boot log messages such as `Memory limited to` and module-range reports are key runtime signals.
- Runtime warnings cover linear-map overflow and inaccessible initrd placement.
- `page_alloc_available` flips only in `mem_init()`, which is a useful phase boundary for later MM code that allocates page tables.
