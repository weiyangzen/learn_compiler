# Research: sources/linux/arch/alpha/kernel/pci-sysfs.c

## Purpose
This file implements Alpha-specific PCI sysfs resource mmap support. It creates resource files that understand Alpha sparse/dense mappings, validates mmap ranges, supports legacy bus-space mmap/read/write, and adjusts sysfs attribute names and sizes to match the underlying hose address model.

## Important APIs/Data Structures
- `hose_mmap_page_range()`: common helper mapping a hose’s dense or sparse memory/I/O window into a VMA.
- `pci_mmap_resource()` with sparse/dense wrappers: mmap implementation for per-device BAR resource files.
- `pci_create_resource_files()` / `pci_remove_resource_files()`: sysfs file lifecycle for BAR resource files.
- `pci_adjust_legacy_attr()`, `pci_mmap_legacy_page_range()`, `pci_legacy_read()`, and `pci_legacy_write()`: legacy PCI bus-space support.
- Helpers `__pci_mmap_fits()`, `sparse_mem_mmap_fits()`, `__legacy_mmap_fits()`, and `has_sparse()`.

## Control Flow
For device BARs, sysfs mmap enters `pci_mmap_resource()`, which identifies the BAR index from `attr->private`, rejects exclusive iomem mappings, validates the requested VMA length in sparse or dense address units, converts the resource start into bus-relative space, then maps through the hose’s chosen sparse/dense window. Resource-file creation chooses naming/layout based on whether the hose exposes sparse and/or dense mappings; it can create one file (`resourceN`, `resourceN_sparse`, or `resourceN_dense`) or paired sparse+dense files. Legacy mmap/read/write paths do the same validation and address translation for per-bus legacy windows.

## Dependencies
- PCI core and sysfs support from `<linux/pci.h>`.
- Alpha `pci_controller` hose semantics and sparse/dense address conventions supplied by architecture PCI code.
- Generic VMA helpers like `io_remap_pfn_range()` and `vma_pages()`.

## Integration Points
- Consumed by PCI sysfs infrastructure for Alpha devices and buses.
- Uses hose layout built by `pci.c` and chipset files such as `core_tsunami.c` or `core_wildfire.c`.
- Legacy read/write helpers depend on `inb/inw/inl` and `outb/outw/outl` from `io.c`.

## Risks
- Sparse mappings alter address granularity by shifting by 5, so size/offset calculations are easy to get wrong.
- User mmap validation is strict; bugs here either expose too much bus space or reject legitimate mappings.
- The file assumes hose sparse/dense bases accurately reflect chipset capabilities, including special CIA sparse size rules.
- `pci_legacy_write()` passes arguments in the architecture `out*` calling convention; reviewers must remember Alpha’s function signatures.

## Test/Build Signals
- Build signals: depends on Alpha PCI hose definitions and integrates with PCI sysfs bin attributes.
- Runtime signals: `WARN()` messages when a process tries to mmap beyond BAR or legacy limits; sysfs resource file presence/naming reflects sparse/dense capability.
- No local tests exist; validation is working userspace mmap of PCI BARs and correct legacy I/O access on Alpha.
