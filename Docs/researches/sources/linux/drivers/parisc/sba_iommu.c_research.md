# Research: sources/linux/drivers/parisc/sba_iommu.c

## Purpose
`sba_iommu.c` initializes and operates the PA-RISC System Bus Adapter IOMMU for Astro, Ike, REO, and Pluto systems. It manages I/O virtual address space, maps/unmaps DMA buffers and scatterlists, programs IOC page-directory hardware, reserves chipset address windows, exposes diagnostics through procfs, and supplies LBA resource-routing helpers.

## Important APIs/Data Structures
- `struct sba_device` and `struct ioc` hold SBA/IOC hardware addresses, pdir state, resource bitmap, locks, resource reservations, and linked-list state.
- `sba_ops` is the DMA map operations table installed into `hppa_dma_ops`.
- `sba_search_bitmap()`, `sba_alloc_range()`, and `sba_free_range()` manage pdir resource bitmap allocation.
- `sba_io_pdir_entry()` writes one little-endian valid I/O pdir entry with coherent index bits.
- `sba_map_single()`, `sba_unmap_phys()`, `sba_map_sg()`, and `sba_unmap_sg()` implement the runtime DMA API.
- `sba_ioc_init()` and `sba_ioc_init_pluto()` program IOC translation for legacy and Pluto-style hardware.
- `sba_get_iommu()`, `sba_directed_lmmio()`, and `sba_distributed_lmmio()` are used by PCI host bridge code.

## Control Flow
`sba_init()` registers a parisc driver for supported SBA/BCPORT devices. Probe maps the SBA registers, identifies the chipset revision, counts global IOCs, allocates `sba_device`, initializes IOC locks, gets PAT resources if applicable, performs hardware setup, initializes pdir/resource maps, installs `hppa_dma_ops`, and creates procfs diagnostics. Runtime single-buffer mapping gets the device IOC with `GET_IOC()`, rounds length to I/O page size, allocates bitmap space under `res_lock`, fills pdir entries, syncs pdir flushes, and returns an IOVA. Unmapping invalidates pdir entries, purges the IOC TLB via `IOC_PCOM`, frees bitmap space, and flushes posted purges. Scatter/gather mapping uses `iommu_coalesce_chunks()` and `iommu_fill_pdir()` from `iommu-helpers.h`.

## Dependencies
The driver depends on PA-RISC parisc-device discovery, PDC/PAT firmware, LBA register programming through `lba_set_iregs()`, shared IOMMU helpers, Linux DMA map ops, scatterlist APIs, procfs/seq_file, PA-RISC cache/pdir assembly helpers, MMIO accessors, and resource management.

## Integration Points
`lba_pci.c` calls `sba_get_iommu()` to attach an IOC to each PCI HBA and calls `sba_distributed_lmmio()`/`sba_directed_lmmio()` to derive legacy PCI memory windows. `iommu.h` exposes `GET_IOC()` for DMA paths. The global `sba_list` is exported for AGP/PARISC consumers and diagnostics.

## Risks
This code is hardware-workaround dense. Allocation alignment is tied to IOC purge requirements, and the PA8700/Piranha 128 KiB pdir bug reserves or realigns memory in nontrivial ways. Missing IOC lookup returns DMA mapping failure, while pdir exhaustion panics. Several initialization failures panic or BUG. Multi-IOC procfs output explicitly uses only IOC 0. Correctness depends on cache flush/sync behavior for noncoherent I/O pdirs.

## Test/Build Signals
Runtime signals include SBA revision boot logs, `hppa_dma_ops` installation, valid `/proc/bus/runway/sba_iommu` or `/proc/bus/mckinley/sba_iommu`, stable DMA on PCI devices under LBA, correct map/unmap under SG and single-buffer workloads, no pdir exhaustion under stress, and working resource windows reported through LBA. Build should cover 32-bit/64-bit, PAT/non-PAT, Pluto and Astro/Ike paths, procfs, and optional AGP reservation.
