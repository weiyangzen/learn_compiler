# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_common.c

## Purpose
`hinic_common.c` provides small common data-format helpers for the HiNIC driver, mainly endian conversion of 32-bit command buffers and scatter-gather entry address conversion.

## Important APIs/data structures
The exported functions are `hinic_cpu_to_be32()`, `hinic_be32_to_cpu()`, `hinic_set_sge()`, and `hinic_sge_to_dma()`. They operate on raw buffers and `struct hinic_sge`, which stores high 32 bits, low 32 bits, and length of a DMA address segment.

## Control flow
The endian helpers treat the input as an array of `u32` and convert `len / sizeof(u32)` entries in place. `hinic_set_sge()` splits a `dma_addr_t` into high and low 32-bit fields and stores the length. `hinic_sge_to_dma()` reconstructs the original DMA address by shifting `hi_addr` and ORing `lo_addr`.

## Dependencies
This file depends on Linux type definitions, byte-order helpers, DMA address type definitions through the header, and `hinic_common.h`.

## Integration points
These helpers are shared by command, queue, and DMA-oriented HiNIC code that needs firmware or hardware data in big-endian 32-bit units or SGE address fields. The public declarations live in `hinic_common.h` and are linked into `hinic.o`.

## Risks
The endian conversion silently ignores trailing bytes when `len` is not a multiple of 4, so callers must pass structured 32-bit-aligned lengths. `hinic_sge` does not encode endian conversion itself; callers must know whether hardware expects host or big-endian field storage at the point of use.

## Test/build signals
Build signals are successful compilation and linkage into `hinic.o`. Runtime signals include correct DMA command addressing and firmware command payload interpretation, especially on big-endian-sensitive control paths.
