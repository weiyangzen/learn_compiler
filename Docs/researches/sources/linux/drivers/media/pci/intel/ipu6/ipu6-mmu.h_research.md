# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-mmu.h

## Purpose
This header declares the IPU6 MMU and mapping structures used by ISYS and PSYS auxiliary devices. It provides the public interface for MMU lifecycle, hardware readiness, and IOVA map/unmap translation.

## Important APIs/Data Structures
`struct ipu6_mmu_info` owns software page tables, dummy page/table entries, aperture limits, supported page sizes, a serialization lock, and the DMA mapping back pointer. `struct ipu6_mmu` owns one or more MMU hardware blocks, MMU ID, page-table base, trash-buffer state, ready flag, and `tlb_invalidate()` callback. Constants `ISYS_MMID` and `PSYS_MMID` identify the two device classes.

## Control Flow
PCI initialization calls `ipu6_mmu_init()` with the subsystem base and hardware variant. Runtime PM calls `ipu6_mmu_hw_init()` before hardware use and `ipu6_mmu_hw_cleanup()` before power-down. DMA users call `ipu6_mmu_map()` and `ipu6_mmu_unmap()` through the IPU6 DMA layer.

## Dependencies
The header depends on list and spinlock types, Linux integer types, and forward declarations for devices, pages, and IPU6 hardware variants.

## Integration Points
`struct ipu6_bus_device` instances for ISYS and PSYS hold pointers to `struct ipu6_mmu`. Platform data from `ipu6.c` and `ipu6.h` supplies the MMU block layouts consumed by `ipu6_mmu_init()`.

## Risks
The public structures expose internal fields, so consumers could bypass lifecycle assumptions if modified outside the MMU implementation. The `ready` flag protects hardware invalidation but not software map/unmap validity by itself.

## Test/Build Signals
Compilation ensures all users agree on MMU structure layout. Runtime signals include clean MMU init/cleanup, hardware init/cleanup across PM transitions, successful DMA buffer mapping, and valid IOVA-to-physical lookups for mapped addresses.
