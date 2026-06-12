# Research: sources/linux/drivers/iommu/intel/debugfs.c

## Purpose

`debugfs.c` exposes Intel VT-d/IOMMU state through debugfs. It creates `/sys/kernel/debug/iommu/intel/` files for register dumps, root/context/PASID translation structures, queued invalidation state, interrupt-remapping tables when enabled, and invalidation latency controls. It also creates per-device and per-device-PASID directories so developers can inspect the page tables backing a default domain or a PASID-bound domain.

This file is diagnostic rather than part of normal translation setup. Its readers walk live hardware tables and driver metadata, so it is tightly coupled to the locking, table formats, and capability bits defined by the Intel IOMMU core.

## Important APIs/Data Structures

`struct tbl_walk` is a small per-walk cursor used while printing root, context, and PASID table entries. It carries the bus/devfn/PASID being printed and points at the current `root_entry`, `context_entry`, and optional `pasid_entry`.

`struct iommu_regset` maps a VT-d register offset to a printable name. The two static arrays split 32-bit MMIO registers from 64-bit MMIO registers, and `iommu_regset_show()` uses `readl()` or `readq()` accordingly.

The file relies heavily on shared Intel IOMMU structures from `iommu.h`: `struct intel_iommu`, `struct dmar_drhd_unit`, `struct root_entry`, `struct context_entry`, `struct dma_pte`, `struct q_inval`, `struct ir_table`, `struct device_domain_info`, and `struct dev_pasid_info`.

The main public functions are `intel_iommu_debugfs_init()`, `intel_iommu_debugfs_create_dev()`, `intel_iommu_debugfs_remove_dev()`, `intel_iommu_debugfs_create_dev_pasid()`, and `intel_iommu_debugfs_remove_dev_pasid()`. They are compiled as real functions only when debugfs support is enabled through the declarations in `iommu.h`.

## Control Flow

Initialization starts in `intel_iommu_debugfs_init()`. It creates the top-level `intel` debugfs directory and static files: `iommu_regset`, `dmar_translation_struct`, `invalidation_queue`, optionally `ir_translation_struct`, and writable `dmar_perf_latency`.

`iommu_regset_show()` enters an RCU read-side critical section and iterates active IOMMUs. For each unit it validates the register base, locks `iommu->register_lock`, reads all listed 32-bit and 64-bit MMIO registers, prints them through `seq_file`, and unlocks.

`dmar_translation_struct_show()` checks each active IOMMU's `DMAR_GSTS_REG` for translation enablement and calls `root_tbl_walk()`. `root_tbl_walk()` locks `iommu->lock`, prints the root-table physical address, and scans all buses. `ctx_tbl_walk()` asks `iommu_context_addr()` for each devfn, skips absent contexts, and prints either the legacy context entry or, in scalable mode, descends into the PASID directory and PASID tables through `pasid_dir_walk()` and `pasid_tbl_walk()`.

Per-device page-table dumps enter through `dev_domain_translation_struct_show()` or `pasid_domain_translation_struct_show()`, both of which call `domain_translation_struct_show()`. That function matches the device segment to an active IOMMU, checks translation enablement, locks `iommu->lock`, locates the context, selects either the legacy second-stage root or a scalable-mode PASID entry root according to PGTT, then recursively walks the DMA page tables with `pgtable_walk_level()`.

`invalidation_queue_show()` scans active IOMMUs, skips units without queued invalidation, locks `qi->q_lock`, prints base/head/tail, and dumps every descriptor slot and status. The descriptor width is controlled by `qi_shift(iommu)`, so scalable-mode queues print four quadwords while legacy queues print two.

With `CONFIG_IRQ_REMAP`, `ir_translation_struct_show()` prints interrupt remapping entries and posted interrupt entries. It uses `irq_2_ir_lock` while iterating the shared interrupt remapping table.

`dmar_perf_latency` uses `single_open()` for reads and a custom write handler. Reads snapshot latency counters for all active IOMMUs. Writes parse integer values: `0` disables all tracked latency classes, `1` enables IOTLB invalidation latency, `2` enables device-TLB invalidation latency, and `3` enables interrupt-entry-cache invalidation latency.

## Dependencies

The file depends on Linux debugfs and seq-file helpers, PCI formatting helpers, RCU iteration over DMAR units, and MMIO accessors. It includes `iommu.h` for VT-d register offsets, capability helpers, table entry structures, queue structures, and public lifecycle hooks; `pasid.h` for PASID directory/table helpers; and `perf.h` for latency-control helpers.

Runtime dependencies include valid `iommu->reg`, `iommu->root_entry`, `iommu->qi`, optional `iommu->ir_table`, per-device `dev_iommu_priv_get()` state, and the global `iommu_debugfs_dir`. The walkers also assume that physical table addresses can be converted through `phys_to_virt()` because they target driver-owned low-level tables.

## Integration Points

`intel_iommu_init()` calls `intel_iommu_debugfs_init()` when the IOMMU is not globally disabled. Device probe and release paths in `iommu.c` call the per-device create/remove functions. PASID attachment/removal paths call the per-PASID create/remove functions.

The translation structure dumps integrate with `iommu_context_addr()`, `context_present()`, `dma_pte_present()`, `dma_pte_superpage()`, PASID entry helpers, and `DMAR_RTADDR_REG` scalable-mode state. The invalidation queue view integrates with `dmar.c` queued invalidation state, while the latency view integrates with performance/latency tracking used by queued invalidation submission.

Interrupt remapping output integrates with the IRQ remapping implementation through `irq_2_ir_lock`, `struct irte`, and `iommu->ir_table`.

## Risks

The page-table walkers are diagnostic and can race with map/unmap operations. `domain_translation_struct_show()` explicitly notes that `iommu->lock` prevents domain attach/detach while walking but does not fully protect against page table pages being freed by unmap unless the unmap path uses RCU-safe freeing.

Several paths walk hardware-controlled or firmware-derived tables. Incorrect capability interpretation, stale physical pointers, or freed PASID/debugfs private data can produce bad dumps or faults. The per-PASID debugfs private pointer is a `struct dev_pasid_info`, so callers must remove the debugfs directory before freeing that object.

Debugfs output can be large: full root/context/PASID scans, page-table scans, invalidation queues, and interrupt remapping tables may be expensive on systems with many entries. The code filters absent entries but still traverses broad fixed-size spaces.

MMIO register reads are protected by `register_lock`, but most debugfs readers are observation-only and do not serialize against every possible state transition. Output should be treated as a live snapshot, not an atomic dump of the entire IOMMU subsystem.

## Test/Build Signals

This file is gated by `CONFIG_INTEL_IOMMU_DEBUGFS`; declarations in `iommu.h` become no-op stubs when the option is disabled. Interrupt remapping debug output additionally depends on `CONFIG_IRQ_REMAP`.

Build coverage should confirm that all debugfs file operations compile with the current `seq_file`, debugfs, PASID, and IRQ remapping APIs. Runtime signals include the presence of `/sys/kernel/debug/iommu/intel/iommu_regset`, sensible register dumps, per-device `domain_translation_struct` files after device probe, and successful latency control writes of `0` through `3`.

Useful functional checks are booting with Intel IOMMU enabled, reading each debugfs file under light DMA activity, attaching a PASID-capable domain and confirming a PASID subdirectory appears, and validating that removing a device or PASID removes its debugfs directory without dangling private data.
