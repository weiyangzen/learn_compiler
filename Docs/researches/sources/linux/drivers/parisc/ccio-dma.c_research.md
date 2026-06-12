# Research: sources/linux/drivers/parisc/ccio-dma.c

## Purpose
`ccio-dma.c` implements DMA mapping and MMIO resource routing for first-generation PA-RISC cache-coherent U2/Uturn I/O adapters. It programs CCIO into virtual mode, manages an I/O page directory and resource bitmap, supplies `dma_map_ops`, exposes optional proc diagnostics, provides IOMMU lookup for child devices, handles the Cujo 2.0 corruption workaround, and expands/requests IOC-routed MMIO windows for bridges such as Dino.

## Important APIs and Data Structures
- `struct ioa_registers` models the U2/Uturn IOA register layout used for mode, range, TLB, and page-directory programming.
- `struct ioc` stores mapped IOA registers, resource bitmap, I/O PDIR base/size, allocation hint, lock, optional stats, Cujo workaround flag, chain ID shift, linked-list pointer, hardware path, fake PCI data, and two routed MMIO resources.
- DMA ops are in `ccio_ops`: `dma_supported`, `alloc`, `free`, `map_phys`, `unmap_phys`, `map_sg`, `unmap_sg`, and common sg/page helpers.
- Resource APIs exported to peers are `ccio_get_iommu()`, `ccio_cujo20_fixup()`, `ccio_allocate_resource()`, and `ccio_request_resource()`.
- Mapping helpers include `ccio_alloc_range()`, `ccio_free_range()`, `ccio_io_pdir_entry()`, `ccio_mark_invalid()`, and `ccio_clear_io_tlb()`.

## Control Flow
- Probe matches U2/Uturn PA-RISC IOA devices, allocates an `ioc`, links it into `ioc_list`, maps registers, initializes the I/O PDIR and resource map, registers routed MMIO resources, sets global `hppa_dma_ops`, stores IOMMU data in platform state, and optionally creates `/proc/bus/runway/ccio` diagnostics.
- `ccio_ioc_init()` sizes IOVA space from total RAM divided by number of CCIO adapters, clamps it, allocates and clears the PDIR and bitmap, initializes `res_hint` and `res_lock`, programs chain ID mask and PDIR base, enables normal virtual mode, and invalidates hardware I/O TLB entries.
- `ccio_map_single()` aligns a physical range to I/O pages, locks the IOC bitmap, allocates a PDIR range, writes PDIR entries with direction-specific hint bits, and returns the IOVA plus original page offset.
- `ccio_unmap_phys()` normalizes the IOVA, locks the IOC, marks PDIR entries invalid, purges TLB entries, frees bitmap resources, and unlocks.
- `ccio_map_sg()` uses `iommu_coalesce_chunks()` and `iommu_fill_pdir()` from `iommu-helpers.h` to allocate and program coalesced scatter/gather mappings under one lock; `ccio_unmap_sg()` unmaps each DMA segment.
- MMIO resource helpers either allocate under existing IOC routed regions or expand routed registers and Linux resources before allocating/requesting child bridge windows.

## Dependencies
- PA-RISC low-level I/O, cache flush/sync assembly helpers, page constants, parisc device hierarchy, and global `hppa_dma_ops`.
- Generic DMA mapping, scatterlist, IOMMU helper, resource, procfs, seq_file, PCI, and reboot-related kernel headers.
- Internal PA-RISC `iommu.h` and `iommu-helpers.h`.
- Dino uses `ccio_get_iommu()`, `ccio_allocate_resource()`, `ccio_request_resource()`, and `ccio_cujo20_fixup()` when `CONFIG_IOMMU_CCIO` is enabled.

## Integration Points
- Registered through a PA-RISC driver at `arch_initcall(ccio_init)`.
- Child PCI/GSC devices obtain the controlling IOC through hardware-path ancestry and platform data.
- The global DMA mapping layer uses `hppa_dma_ops = &ccio_ops` after probe.
- Dino card-mode setup requests/allocates MMIO ranges through the CCIO resource helpers.
- Optional procfs entries expose IOC state and bitmap for diagnostics.

## Risks
- Resource bitmap allocation panics on exhaustion or unsupported mapping size; this is intentional but high impact under DMA pressure.
- Correctness depends on strict pairing of map/unmap sizes and offsets; mismatches can leave stale PDIR or bitmap state.
- PDIR entry construction uses PA-RISC inline assembly and cache flush ordering; subtle changes can break DMA coherency.
- IOVA space sizing is heuristic and global to discovered CCIO count; unusual memory/device mixes may stress the bitmap.
- `ccio_allocate_resource()` can expand IOC ranges and write hardware range registers; mistakes can conflict with firmware-assigned child resources.
- `hppa_dma_ops` is global, so probe order and partial probe failure matter.

## Test and Build Signals
- Build with `CONFIG_IOMMU_CCIO`; optional diagnostics require `CONFIG_PROC_FS`.
- Boot logs should report found U2/UTurn devices and successful CCIO initialization.
- DMA tests should cover single mappings, consistent allocations, scatter/gather coalescing, unmap paths, segment-boundary constraints, and sub-cacheline `SAFE_DMA` behavior.
- Resource tests should cover Dino allocation through existing and expanded IOC windows, no-IOC fallback, and Cujo 2.0 bad-page reservation.
