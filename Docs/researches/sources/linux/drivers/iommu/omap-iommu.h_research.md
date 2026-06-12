# Research: sources/linux/drivers/iommu/omap-iommu.h

## Purpose
`omap-iommu.h` defines the private OMAP IOMMU hardware model shared by the main driver and debug support. It declares software structures, MMU register offsets, bit encodings, page-size helpers, exported internal helpers, and inline MMIO accessors used by `omap-iommu.c`.

## Important APIs/Data Structures
- `for_each_iotlb_cr(obj, n, __i, cr)` iterates hardware TLB CAM/RAM entries by repeatedly calling `__iotlb_read_cr()`.
- `struct iotlb_entry` is the software description of a TLB/page-table entry: device address, physical address, page size, preserved/valid flags, endian, element size, and mixed-size attributes.
- `struct omap_iommu_device` stores the per-domain page table and hardware instance pointer for one OMAP IOMMU in a domain.
- `struct omap_iommu_domain` wraps `struct iommu_domain` and stores the attached device, lock, number of IOMMUs, and mirrored per-IOMMU data.
- `struct omap_iommu` is the core hardware instance structure, with MMIO base, syscfg regmap, active domain, debug directory, locks, current page directory, DMA address, saved register/TLB context, revision-specific flags, `struct iommu_device`, and power state.
- `struct omap_iommu_arch_data` is the per-client binding from an IOMMU consumer to one or more OMAP IOMMU instances.
- `struct cr_regs` and `struct iotlb_lock` model CAM/RAM entries and MMU lock/victim register fields.

## Control Flow
This header does not execute a flow by itself, but it establishes the contract used by the `.c` file. Register offsets such as `MMU_TTB`, `MMU_CNTL`, `MMU_LOCK`, `MMU_CAM`, and `MMU_RAM` drive the enable, TLB load, and fault paths. IRQ bit masks group hardware faults into table-walk and TLB-miss modes. Page-size macros convert between byte sizes and OMAP CAM encodings, allowing map code to select the right L1/L2 descriptor routine.

The inline accessors `iommu_read_reg()` and `iommu_write_reg()` centralize raw MMIO access. `iotlb_cr_valid()` checks whether a read CAM/RAM entry has the valid bit set. Debugfs declarations compile either to real functions or empty inline stubs depending on `CONFIG_OMAP_IOMMU_DEBUG`.

## Dependencies
The header depends on Linux bit operations and `linux/iommu.h`. Its declarations assume definitions from kernel types, DMA-address conventions, and the OMAP page-table header used by the implementation. The debugfs function declarations depend on conditional configuration rather than exposing debugfs details here.

## Integration Points
`omap-iommu.c` uses almost every symbol in this header. `omap-iommu-debug.c` can use the exposed internal structures and debugfs hooks. Consumer binding code stores `struct omap_iommu_arch_data` in `dev_iommu_priv`, making this header part of the OMAP-specific bridge to the generic IOMMU core.

## Risks
The header encodes hardware register values directly; mistakes in bit masks or page-size conversions affect TLB management and page-table programming globally. `iommu_read_reg()`/`iommu_write_reg()` use raw relaxed accessors without barriers, so ordering must be supplied by higher-level code where needed. The page-size helper macros are expression-heavy and return `-1` in a value context for invalid sizes, so callers must validate before using encodings.

## Test/Build Signals
Build failures here usually appear as compile errors across `omap-iommu.c` and debug code because structure fields and register constants are central. Runtime validation comes indirectly from successful probe, TLB save/restore, page-size map/unmap coverage, and IRQ handling. Debug builds using `CONFIG_OMAP_IOMMU_DEBUG` should confirm both real debugfs declarations and stubbed non-debug paths remain consistent.
