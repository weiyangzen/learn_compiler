# Research: sources/linux/include/linux/io.h

## Purpose
This header gathers common memory-mapped I/O, remapping, managed mapping, write-combining, and physical memory remap declarations layered above architecture `asm/io.h`. It provides cross-architecture fallbacks and shared helpers for drivers and memory-management code.

## Important APIs/Data Structures
Declared APIs include `__iowrite32_copy()`, `__ioread32_copy()`, `__iowrite64_copy()`, `ioremap_page_range()`, `vmap_page_range()`, managed `devm_ioremap*()`, `devm_iounmap()`, `devm_memremap()`, `devm_memunmap()`, `memremap()`, and `memunmap()`. The `MEMREMAP_*` flags describe cacheability and encryption/decryption mapping intent. Write-combining helpers include `arch_phys_wc_add()`, `arch_phys_wc_del()`, `arch_phys_wc_index()`, `devm_arch_phys_wc_add()`, `arch_io_reserve_memtype_wc()`, and `devm_arch_io_reserve_memtype_wc()`.

## Control Flow
Architecture headers provide low-level I/O primitives first. This header fills in default managed, WC, PCI config-space, and strict-devmem helpers around them. On MMU builds, page-range remapping is provided externally; non-MMU builds use no-op success stubs. `pci_remap_cfgspace()` prefers non-posted `ioremap_np()` and falls back to `ioremap()`. `range_is_allowed()` either iterates PFNs through `devmem_is_allowed()` or returns true when strict devmem is disabled.

## Dependencies
The header depends on `linux/sizes.h`, `linux/types.h`, `linux/init.h`, `asm/io.h`, and `asm/page.h`. Conditional behavior depends on `CONFIG_MMU`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_PCI`, and `CONFIG_STRICT_DEVMEM`.

## Integration Points
Device drivers use the `devm_ioremap*()` family for MMIO resources and `memremap()` for physical memory with selected attributes. PCI code uses `pci_remap_cfgspace()`. `/dev/mem`-style access and architecture memory type tracking integrate through `range_is_allowed()` and WC reservation helpers.

## Risks
Wrong cacheability flags can cause data corruption or poor device behavior. `memremap()` and `ioremap()` mappings are not interchangeable for every resource type. Strict devmem checks depend on per-PFN policy. Some helpers are stubs under specific configs, so callers must handle NULL or no-op behavior.

## Test/Build Signals
Build matrix coverage should include MMU/non-MMU, PCI/non-PCI, and strict-devmem configurations. Runtime signals include successful managed resource cleanup, correct PCI config access ordering, and expected denial/allowance of devmem PFN ranges.
