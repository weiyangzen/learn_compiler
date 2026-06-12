# Research: sources/linux/arch/powerpc/kexec/file_load_64.c

## Purpose
This file provides the 64-bit PowerPC-specific support layer for `kexec_file_load`, especially crash-kernel memory shaping, extra FDT sizing/population, exclude-range checks, backup/elfcorehdr segment loading, and final cleanup.

## Important APIs/Data Structures
- `struct umem_info` tracks temporary buffers for `linux,usable-memory` and `linux,drconf-usable-memory` property generation.
- `arch_check_excluded_range()` consults `image->arch.exclude_ranges`.
- Crashdump helpers include `load_backup_segment()`, `load_elfcorehdr_segment()`, `load_crashdump_segments_ppc64()`, and `setup_purgatory_ppc64()`.
- FDT-related helpers include `update_usable_mem_fdt()`, `kexec_extra_fdt_size_ppc64()`, `setup_new_fdt_ppc64()`, `copy_property()`, and `update_pci_dma_nodes()`.
- Lifecycle hooks include `arch_kexec_kernel_image_probe()` and `arch_kimage_file_post_load_cleanup()`.

## Control Flow
The file-load path begins by collecting exclude ranges, then later uses those ranges while placing buffers. For crash kernels it builds backup and elfcorehdr segments, computes additional FDT slack, injects usable-memory restrictions into the new FDT, reserves crash/backup regions in the FDT memreserve map, refreshes CPU and PCI DMA nodes, and programs extra purgatory symbols such as `backup_start`, `run_at_load`, and OPAL addresses. Cleanup frees all temporary crash/FDT/buffer allocations after load completion or teardown.

## Dependencies
- Generic kexec file-loader core, libfdt, OF tree traversal, dynamic reconfiguration memory helpers, crash-memory range helpers, OPAL/LPAR feature detection, PLPKS helpers, and `kexec_elf64_ops`.

## Integration Points
- Supplies `kexec_file_loaders[]` for the architecture.
- Works closely with `elf_64.c`, `file_load.c`, `crash.c`, and `core_64.c`.
- Shapes the next kernel’s FDT so crash kernels use only safe memory and so kexec boots see up-to-date CPU/DMA topology.

## Risks
- Memory-range restriction logic is complex and critical for kdump safety; off-by-one or overlap mistakes can corrupt the crashed kernel image or exclude needed RAM.
- FDT sizing and reserve-map logic must anticipate hotplug growth and firmware-specific properties.
- Cleanup must match all allocations exactly because repeated load/unload flows depend on it.

## Test/Build Signals
- Built only with `CONFIG_KEXEC_FILE`.
- Practical validation includes normal file-based kexec, kdump image loading, memory/CPU hotplug-aware crash images, OPAL/LPAR boots, and post-load cleanup correctness.
