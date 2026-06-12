# Research: sources/linux/drivers/iommu/amd/debugfs.c

## Purpose
This file implements optional debugfs inspection for AMD IOMMU internals. It exposes per-IOMMU MMIO register reads, PCI capability register reads, command buffer dumps, and global device/interrupt remapping table dumps keyed by a user-selected device ID.

## Important APIs/Data Structures
The file uses debugfs, seq_file helpers, PCI config access, AMD IOMMU lists and tables, and IRQ remapping structures. Per-IOMMU files are `mmio`, `capability`, and `cmdbuf`. Global files are `devid`, `devtbl`, and `irqtbl`. A static `sbdf` stores the selected segment/BDF for the global table readers. It uses `DEFINE_SHOW_STORE_ATTRIBUTE` and `DEFINE_SHOW_ATTRIBUTE` to build file operations.

## Control Flow
`amd_iommu_debugfs_setup()` creates `debug/iommu/amd`, then one directory per IOMMU named `iommuNN`, initializes debug offsets, and creates the per-IOMMU files. Writing an offset to `mmio` or `capability` stores a validated offset in the target `amd_iommu`; reading then prints the selected register value. Writing `devid` parses either `seg:bus:slot.func` or `bus:slot.func`, validates it against known PCI segments and rlookup tables, and stores the SBDF. Reading `devtbl` dumps that device's DTE. Reading `irqtbl` dumps valid IRTEs for the selected device if interrupt remapping is enabled.

## Dependencies
This file depends on `CONFIG_AMD_IOMMU_DEBUGFS`, generic `IOMMU_DEBUGFS`, AMD internal headers, and `../irq_remapping.h`. It assumes global AMD IOMMU and PCI segment lists are initialized before setup, and that IRQ remapping tables are available when `irqtbl` is read.

## Integration Points
The setup function is declared in `amd_iommu.h` and called from AMD initialization after successful driver setup. Debugfs files expose hardware and table state to privileged users for diagnostics. The code integrates with both 32-bit and 128-bit IRTE modes through `amd_iommu_guest_ir`.

## Risks
The Kconfig warning is justified: this code exposes low-level hardware state and table contents. The global `sbdf` is shared across readers and writers, so concurrent users can affect each other's selected device. Dumps take locks for command buffers and IRQ tables, but MMIO/capability offset state is per-IOMMU and mutable from debugfs. Bounds checks limit offsets but do not make arbitrary inspection production-safe.

## Test/Build Signals
Build signals require `CONFIG_AMD_IOMMU_DEBUGFS=y` and `CONFIG_IOMMU_DEBUGFS=y`. Runtime signals include creation of `debug/iommu/amd`, per-IOMMU directories, successful offset writes/reads for `mmio` and `capability`, command buffer dumps, valid `devid` parsing, DTE dumps, and IRTE dumps when interrupt remapping is enabled.
