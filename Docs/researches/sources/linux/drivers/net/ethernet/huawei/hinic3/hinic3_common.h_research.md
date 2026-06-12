# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_common.h

## Purpose
`hinic3_common.h` declares shared utility types and helpers used across the hinic3 driver. It centralizes minimum page size, aligned DMA allocation metadata, generic wait-result semantics, SGE layout, and common helper prototypes.

## Important APIs/Data Structures
`HINIC3_MIN_PAGE_SIZE` defines the 4 KiB minimum page granularity. `struct hinic3_dma_addr_align` records original and aligned coherent DMA addresses and sizes. `enum hinic3_wait_return` defines completion, still-waiting, and error states for polling helpers. `struct hinic3_sge` is the common little-endian scatter-gather entry with high address, low address, length, and reserved fields. `hinic3_set_sge` fills an SGE from a DMA address and little-endian length. Prototypes expose aligned DMA allocation/free, timeout polling, and command buffer `swab32`.

## Control Flow
The only inline behavior is `hinic3_set_sge`, which writes upper/lower 32-bit address parts, length, and zero reserved field. Other functions are implemented in `hinic3_common.c` and follow allocate/use/free or poll-until-complete workflows.

## Dependencies
It includes `<linux/device.h>` and relies on kernel DMA address, endian conversion, and integer types available through kernel headers.

## Integration Points
Command queue code uses `struct hinic3_sge` in command WQEs and `hinic3_set_sge` for buffer descriptors. WQ and hardware setup code use aligned DMA helpers for hardware-visible memory. Firmware polling code can share `hinic3_wait_for_timeout`.

## Risks
All SGE fields are little-endian, so callers must pass a correctly endian-converted length. The aligned DMA structure requires callers to free with the original address and real size, not the aligned address. Poll handlers must return the correct enum values or `hinic3_wait_for_timeout` will misclassify errors/timeouts.

## Test/Build Signals
Signals include successful compilation of hinic3 modules, correct SGE encoding in command/Rx/Tx descriptors, DMA API checks with aligned allocations, and polling helper behavior under completion, timeout, and explicit error cases.
