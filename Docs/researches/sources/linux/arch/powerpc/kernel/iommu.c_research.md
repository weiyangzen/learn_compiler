# Research: sources/linux/arch/powerpc/kernel/iommu.c

## Purpose
This file implements the core PowerPC IOMMU/TCE allocation and DMA mapping logic, plus optional IOMMU fault injection, debugfs visibility, table lifetime management, coherent allocation helpers, and the sPAPR IOMMU API integration for group/device registration.

## Important APIs/data structures
- Allocation/mapping core: `iommu_range_alloc`, `iommu_alloc`, `__iommu_free`, `iommu_free`, `ppc_iommu_map_sg`, `ppc_iommu_unmap_sg`, `iommu_map_phys`, `iommu_unmap_phys`, `iommu_alloc_coherent`, `iommu_free_coherent`.
- Table lifecycle: `iommu_init_table`, `iommu_table_clear`, `iommu_table_reserve_pages`, `iommu_table_in_use`, `iommu_tce_table_get`, `iommu_tce_table_put`.
- Permission helpers: `iommu_direction_to_tce_perm`, `iommu_tce_direction`, `iommu_flush_tce`, `iommu_tce_check_ioba`, `iommu_tce_check_gpa`, `iommu_tce_xchg_no_kill`, `iommu_tce_kill`.
- Group/device API: `iommu_register_group`, `iommu_add_device`, `ppc_iommu_register_device`, `ppc_iommu_unregister_device`.
- Key data structures: `struct iommu_table`, `struct iommu_pool`, `struct iommu_table_group`, `struct iommu_domain`, `struct iommu_ops`.

## Control flow
- Boot/setup paths parse `iommu=` and optional fault-injection boot args, initialize per-CPU pool hashes, and optionally register bus notifiers/debugfs interfaces.
- `iommu_init_table` allocates the bitmap, reserves required ranges, divides the table into normal pools plus a large-allocation pool, clears or preserves TCEs depending on crash-dump context, and exposes debugfs state.
- `iommu_range_alloc` chooses a pool, applies DMA mask and alignment constraints, searches the bitmap with fallback passes across pools and the large pool, and updates allocation hints.
- `iommu_alloc` turns a successful bitmap allocation into hardware TCE entries via `tbl->it_ops->set`, with cleanup on transient build failure and flush/mb visibility handling.
- `ppc_iommu_map_sg` walks a scatterlist, allocates TCE ranges per segment, optionally merges adjacent mappings, builds hardware entries, and unwinds all prior work on failure.
- Unmap helpers clear TCEs, update the bitmap, and flush if required.
- Coherent allocation helpers pair `alloc_pages_node`/`free_pages` with IOMMU mappings.
- Under `CONFIG_IOMMU_API`, the file also manages iommu groups, exposes minimal sPAPR domains, registers PHB iommu devices, and wires device/group ownership helpers into the generic IOMMU core.

## Dependencies
- Generic DMA/IOMMU infrastructure from `linux/dma-mapping.h`, `linux/iommu.h`, `linux/iommu-helper.h`.
- PowerPC-specific TCE/table abstractions from `asm/iommu.h`, `asm/tce.h`, `asm/pci-bridge.h`, `asm/vio.h`.
- Optional fault injection, debugfs, crash dump, and fadump helpers.

## Integration points
- Used by PowerPC DMA mapping backends to map scatterlists, physical pages, and coherent buffers.
- Relies on platform-provided `it_ops` callbacks to actually program/clear/flush TCE hardware.
- Integrates with the generic Linux IOMMU API for sPAPR/PHB devices and group ownership.
- Exposes debugfs state and optional bus-notifier fault injection for testing.

## Risks
- Allocation, merging, and unwind paths are stateful and lock-sensitive; mistakes can leak or double-free TCE entries.
- Crash-dump and reserved-range handling intentionally preserve or reclassify existing mappings, which is easy to get wrong.
- The file supports many optional subsystems and buses, so configuration-specific dead code risk is high.
- The sPAPR blocked/platform domain split is explicitly called out as mixed behavior in comments, which is a maintenance warning.

## Test/build signals
- Many build gates: `CONFIG_IOMMU_DEBUGFS`, `CONFIG_FAIL_IOMMU`, `CONFIG_CRASH_DUMP`, `CONFIG_IOMMU_API`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_POWERNV`, `CONFIG_PCI`, `CONFIG_IBMVIO`.
- Runtime signals are correct DMA map/unmap behavior, scatterlist merging, coherent allocations, and IOMMU group/device registration.
- No direct tests are embedded; validation depends on DMA-heavy device activity and platform IOMMU coverage.
