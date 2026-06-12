# Research: sources/linux/drivers/staging/media/ipu7/ipu7-dma.h

## Purpose
Declares the IPU7 DMA/MMU mapping API and mapping state shared by bus devices and subsystem drivers.

## Important APIs/Data Structures
`DMA_ATTR_RESERVE_REGION` is a private high-bit DMA attribute for reserving the firmware code IOVA range. `struct ipu7_dma_mapping` holds an MMU info pointer and IOVA domain. Prototypes cover single/sg/sgtable cache sync, coherent-like allocation/free, mmap, and scatterlist/sgtable map/unmap.

## Control Flow
No control flow is implemented here. Callers allocate or map memory, flush it before firmware use, and unmap/free after use.

## Dependencies
Includes DMA map operations, DMA mapping, IOVA, scatterlist, Linux types, and `ipu7-bus.h`.

## Integration Points
Used by boot, firmware configuration, CPD/code loading, and video buffer paths that need IPU-visible addresses through the IPU MMU.

## Risks
The private `DMA_ATTR_RESERVE_REGION` shares the generic DMA attribute namespace and must not collide with kernel-defined attributes. APIs assume `ipu7_bus_device.mmu` and its `dmap` are initialized.

## Test/Build Signals
Build validation comes from all exported users. Runtime signals include successful boot config allocation, syscom queue use, and scatterlist mapping without MMU faults.
