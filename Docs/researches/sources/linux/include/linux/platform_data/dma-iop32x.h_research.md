# Research: sources/linux/include/linux/platform_data/dma-iop32x.h

## Purpose
This header defines Intel IOP ADMA software/device state and platform data. It supports DMA, XOR, CRC/PQ, and async_tx-style accelerated operations on IOP ADMA hardware.

## Important APIs/data structures
- Constants define descriptor slot size, allocation threshold, device IDs (`DMA0_ID`, `DMA1_ID`, `AAU_ID`), and debug paranoia behavior.
- `struct iop_adma_device` embeds a platform device, hardware ID, descriptor pool DMA/CPU addresses, and common `dma_device`.
- `struct iop_adma_chan` tracks pending work, slot-pool lock, MMIO base, descriptor chain, parent device, common DMA channel, slot allocation state, and IRQ tasklet.
- `struct iop_adma_desc_slot` represents a software descriptor slot with list nodes, hardware descriptor pointer, group/slot accounting, async_tx descriptor, and result pointers for XOR/CRC/PQ checks.
- `struct iop_adma_platform_data` supplies hardware ID, DMA capability mask, and descriptor pool size.

## Control flow
The platform driver instantiates an ADMA device using `iop_adma_platform_data`, allocates a descriptor pool, builds channel slot lists, queues software descriptor slots into hardware chains, and cleans completed work from the IRQ tasklet.

## Dependencies
The header includes Linux types, DMA engine, and interrupt/tasklet definitions. It also assumes list, spinlock, platform-device, and MMIO types from included or surrounding driver headers.

## Integration points
DMA engine and async_tx users see the embedded `dma_device`, `dma_chan`, and `dma_async_tx_descriptor` objects. Platform setup controls which ADMA unit is represented and which capabilities are advertised.

## Risks
Descriptor slot arithmetic is fixed at 32-byte slots; mismatches with hardware descriptor layout corrupt chains. Slot-pool locking and tasklet cleanup are concurrency-sensitive. Capability masks must match the selected hardware ID.

## Test/build signals
Build signals include DMA engine and interrupt type availability. Runtime signals include descriptor pool allocation, channel registration, async_tx operation completion, and correct XOR/CRC/PQ result reporting.
