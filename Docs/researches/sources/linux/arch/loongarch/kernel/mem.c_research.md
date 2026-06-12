# Research: sources/linux/arch/loongarch/kernel/mem.c

## Purpose
Initializes early memblock state for LoongArch by translating EFI firmware memory descriptors into the kernel’s memory and reserved-region model.

## Important APIs/data structures
- `memblock_init()` is the sole entry point in this file.
- Iteration over `efi_memory_desc_t` via `for_each_efi_memory_desc(md)` drives region discovery.
- Global PFN bounds `max_pfn` and `max_low_pfn` are finalized here.

## Control flow
- The function walks every EFI descriptor, classifies it by EFI memory type, adds usable RAM to `memblock.memory`, and reserves firmware/runtime/MMIO and other special regions in `memblock.reserved`.
- Some types, such as ACPI reclaim and unusable memory, are both added and reserved so they stay visible but unavailable.
- After the walk it computes DRAM PFN limits, clamps the memblock current allocation limit to low memory, reserves the first 2 MiB, reserves the kernel image, and assigns NUMA node 0 to all current memory and reserved regions.

## Dependencies
- EFI memory map iteration, initrd/memblock APIs, boot information, and section symbols.
- Later memory consumers in `setup.c` and NUMA code assume this baseline population is correct.

## Integration points
- Called early from `setup_arch()` before page tables and platform memory refinements proceed.
- The initial node assignment is later refined by NUMA-specific code when enabled.

## Risks
- Misclassifying EFI region types would either hide RAM or expose reserved firmware/runtime memory to the allocator.
- The unconditional first-2-MiB reservation is architecture policy; any boot-flow change that needs that region must stay aligned with it.

## Test/build signals
- No explicit tests are present; boot logs and `memblock_dump_all()` later in setup are the practical visibility point.
- Successful boots with correct RAM sizing and reserved-region accounting are the main signal.
