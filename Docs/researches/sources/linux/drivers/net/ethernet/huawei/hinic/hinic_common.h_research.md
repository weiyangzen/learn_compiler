# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_common.h

## Purpose
`hinic_common.h` declares small common utilities and the HiNIC scatter-gather entry layout used across the driver.

## Important APIs/data structures
The main data structure is `struct hinic_sge` with `hi_addr`, `lo_addr`, and `len`. Macros `UPPER_8_BITS()` and `LOWER_8_BITS()` extract byte portions from integer data. Function declarations cover 32-bit endian conversion and SGE DMA address set/get helpers.

## Control flow
The header has no runtime control flow. It defines the shared ABI for helpers implemented in `hinic_common.c` and makes the SGE layout visible to other HiNIC objects.

## Dependencies
It includes `<linux/types.h>` and uses `dma_addr_t`, so consumers must compile in kernel contexts where DMA types are available through included kernel headers.

## Integration points
Other HiNIC source files include this header when they need command buffer endian conversion or DMA SGE manipulation. The helper implementations are linked through `hinic_common.o`.

## Risks
Changing `struct hinic_sge` affects hardware-facing memory layouts. The byte extraction macros are generic and do not perform type checking. Adding helper declarations here without updating `hinic_common.c` would create link failures.

## Test/build signals
Successful compilation of all HiNIC objects that include the header validates declaration availability. Runtime validation is indirect through command and DMA paths that depend on correct SGE address formation.
