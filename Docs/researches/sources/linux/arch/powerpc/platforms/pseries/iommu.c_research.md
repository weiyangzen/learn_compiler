# Research: sources/linux/arch/powerpc/platforms/pseries/iommu.c

## Purpose
Implements pSeries PCI DMA/IOMMU setup. The file covers classic pSeries TCE tables, LPAR hypervisor-backed TCE operations, dynamic DMA window (DDW) creation/removal, direct-DMA prepopulation, and the `iommu_table_group` hooks used by VFIO/SPAPR-style userspace ownership flows.

## Important APIs/data structures
- `struct iommu_table`, `struct iommu_table_group`, and `struct iommu_table_ops` are the core state carriers for default and dynamic windows.
- `struct dynamic_dma_window_prop` mirrors OF DMA-window properties (`liobn`, DMA base, TCE shift, window shift).
- `struct dma_win` tracks active DDWs in `dma_win_list`, including whether the window is direct-mapped.
- `struct ddw_query_response` and `struct ddw_create_response` capture RTAS query/create outputs.
- Allocation/setup helpers: `iommu_pseries_alloc_table()`, `iommu_pseries_alloc_group()`, `iommu_table_setparms_common()`.
- TCE paths: `tce_build_pSeries()`, `tce_build_pSeriesLP()`, `tce_buildmulti_pSeriesLP()`, `tce_freemulti_pSeriesLP()`, `tce_get_pSeriesLP()`.
- DDW paths: `query_ddw()`, `create_ddw()`, `enable_ddw()`, `remove_dma_window_named()`, `reset_dma_window()`.
- Userspace/IOMMU API hooks: `spapr_tce_create_table()`, `spapr_tce_unset_window()`, `spapr_tce_take_ownership()`, `spapr_tce_release_ownership()`.

## Control flow
- Early boot enters `iommu_init_early_pSeries()`, which selects either bare-metal (`pci_dma_bus_setup_pSeries`, `pci_dma_dev_setup_pSeries`) or LPAR (`pci_dma_bus_setup_pSeriesLP`, `pci_dma_dev_setup_pSeriesLP`) setup callbacks, registers memory and OF reconfig notifiers, and installs `dma_iommu_ops`.
- Bare-metal setup allocates per-root-device tables from `linux,tce-base`/`linux,tce-size` and zeroes the backing TCE memory.
- LPAR setup resolves the nearest OF DMA window via `pci_dma_find()`, allocates an `iommu_table_group`, initializes table 0 from either the default window or an existing DDW, and registers an IOMMU group.
- Normal DMA map/unmap operations go through table ops:
  - bare-metal ops write directly into the in-memory TCE table;
  - LPAR ops call `plpar_tce_put`, `plpar_tce_put_indirect`, `plpar_tce_stuff`, and `plpar_tce_get`.
- `enable_ddw()` is the main optimization path for 64-bit or limited-address DMA:
  - serialize with `dma_win_init_mutex`;
  - skip nodes already failed or already configured;
  - query RTAS DDW capabilities;
  - optionally put the PHB in limited address mode;
  - optionally remove/reset the default window if only one window exists;
  - choose page shift and window size from query capabilities, RAM size, DMA mask, and persistent memory presence;
  - create the DDW, add the OF property, track it in `dma_win_list`;
  - optionally pre-map system RAM for direct DMA and/or create a dynamic IOMMU table for the remaining address range.
- `spapr_tce_create_table()` exposes DDW creation to userspace table-group consumers. It restores or preserves the default window when required, creates a new DDW, builds a table, allocates a userspace view, and returns a referenced `iommu_table`.
- `spapr_tce_unset_window()` removes an active window/property and drops the corresponding table.
- Ownership transitions for VFIO-style control use `spapr_tce_take_ownership()` to remove kernel-managed windows and `spapr_tce_release_ownership()` to rebuild a default configuration.
- Hotplug paths use `iommu_mem_notifier()` to populate or clear pre-mapped TCEs for direct windows when memory comes online/offline.
- OF detach uses `iommu_reconfig_notifier()` to remove DMA-window properties, free table groups, and drop `dma_win_list` entries.

## Dependencies
- PowerPC hypervisor wrappers: `plpar_tce_put`, `plpar_tce_put_indirect`, `plpar_tce_stuff`, `plpar_tce_get`.
- RTAS firmware calls for DDW query/create/remove/reset.
- OF/device-tree helpers: `of_get_property`, `of_parse_dma_window`, `of_add_property`, `of_remove_property`, reconfig notifier APIs.
- PCI/EEH state from `struct pci_dn`, PHB `buid`, and PCI controller resource windows.
- IOMMU core and SPAPR TCE userspace APIs under `CONFIG_IOMMU_API` / `CONFIG_SPAPR_TCE_IOMMU`.
- Memory hotplug and RAM walking helpers for direct-map prepopulation.

## Integration points
- Installs pSeries PCI DMA hooks through `pseries_pci_controller_ops`.
- Populates device `dma_offset`, `bus_dma_limit`, and current IOMMU table base used by the DMA API.
- Exposes `iommu_table_group_ops` for userspace-managed SPAPR TCE windows.
- Shares OF properties with firmware and with later boot phases, including kdump reuse of existing DDWs.
- Interacts with DLPAR/OF detach events and memory hotplug to keep DMA windows coherent.

## Risks
- Window replacement is stateful and failure-prone; partial DDW creation/removal can strand the device in a bad DMA configuration if reset/remove calls fail.
- Direct-map DDWs rely on prepopulating TCEs for RAM; stale or missing updates during hotplug would break DMA reachability.
- There are multiple concurrency domains: `dma_win_init_mutex`, `dma_win_list_lock`, OF reconfig, and memory notifiers. Races here would affect live DMA mappings.
- `failed_ddw_pdn_list` permanently suppresses retries for a node after certain failures, which avoids churn but can mask later recovery opportunities.
- Default-window removal is destructive unless reset/backup property restoration works correctly, especially for ownership handoff paths.

## Test/build signals
- Build-time feature splits are significant: `CONFIG_IOMMU_API`, `CONFIG_SPAPR_TCE_IOMMU`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_NUMA`, and kdump paths all change behavior.
- Runtime logging is extensive around DDW query/create/remove/reset and should surface firmware capability mismatches.
- Validation signals include successful `iommu_init_table()` initialization, correct OF property creation/removal, and notifier-driven TCE updates during memory hotplug.
