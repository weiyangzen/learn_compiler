# Research: sources/linux/drivers/iommu/omap-iommu-debug.c

## Purpose

This file implements debugfs support for OMAP IOMMU devices. It exposes read-only files for register dumps, current TLB entries, page-table contents, and TLB-entry count so developers can inspect IOMMU state while a device is attached to a domain.

## Important APIs/Data Structures

- `omap_iommu_debugfs_init()` and `omap_iommu_debugfs_exit()` create and remove the root `omap_iommu` debugfs directory.
- `omap_iommu_debugfs_add()` and `omap_iommu_debugfs_remove()` manage per-device debugfs entries.
- `debug_read_regs()` implements the `regs` file through `omap_iommu_dump_ctx()` and `omap2_iommu_dump_ctx()`.
- `tlb_show()` and `pagetable_show()` back seq-file debugfs views for TLB and page-table data.
- `iommu_debug_lock` serializes debugfs reads, and `obj->page_table_lock` protects page-table walking.

## Control Flow

Initialization creates the global debugfs root. For each OMAP IOMMU, `omap_iommu_debugfs_add()` creates a per-device directory with `nr_tlb_entries`, `regs`, `tlb`, and `pagetable`. Each reader rejects detached devices with `-EPERM`.

Register reads allocate a temporary buffer sized to the user read, take the debug lock, power the IOMMU with runtime PM, print selected MMU registers with `iommu_read_reg()`, copy to userspace, and free the buffer. TLB reads snapshot valid TLB CAM/RAM entries while preserving the current hardware TLB lock. Page-table reads walk first-level and second-level OMAP IOPTE tables under the page-table spinlock and print non-empty entries.

## Dependencies

The file depends on debugfs, seq_file helpers, runtime PM, userspace copy helpers, OMAP IOMMU platform data, and OMAP-specific page-table and IOMMU internals from `omap-iopgtable.h` and `omap-iommu.h`.

## Integration Points

The core OMAP IOMMU driver calls the add/remove/init/exit hooks as devices and the module lifecycle change. Debugfs consumers can inspect live hardware state under `/sys/kernel/debug/omap_iommu/<name>/`. Runtime PM integration allows register and TLB reads without assuming the hardware is already powered.

## Risks

Debugfs reads are diagnostic and can fail for detached devices. `debug_read_regs()` allocates a buffer as large as the user read count, so very large reads can cause avoidable allocation pressure. Page-table walking assumes the OMAP page-table format and locking rules remain consistent. Runtime PM errors from `pm_runtime_get_sync()` are not explicitly checked.

## Test/Build Signals

Build coverage requires OMAP IOMMU internals and debugfs support. Runtime signals include debugfs directory creation, readable `regs`, `tlb`, and `pagetable` files for attached devices, correct `-EPERM` behavior when detached, no runtime PM warnings during reads, and stable output while mappings change under lock.
