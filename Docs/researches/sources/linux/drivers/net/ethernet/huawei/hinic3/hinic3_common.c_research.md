# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_common.c

## Purpose
`hinic3_common.c` provides small shared helpers for the hinic3 driver: aligned coherent DMA allocation/free, polling with a driver-specific wait-result enum, and command queue buffer dword swapping.

## Important APIs/Data Structures
Public functions are `hinic3_dma_zalloc_coherent_align`, `hinic3_dma_free_coherent_align`, `hinic3_wait_for_timeout`, and `hinic3_cmdq_buf_swab32`. The primary data structure is `struct hinic3_dma_addr_align`, which stores original and aligned virtual/physical addresses plus the actual allocation size.

## Control Flow
Aligned DMA allocation first tries to allocate exactly `size` bytes; if the DMA address already satisfies `align`, that allocation is used. Otherwise it frees the first allocation, allocates `size + align`, computes the aligned physical address, and derives the aligned virtual address by offset. The free helper always frees the original allocation and real size. `hinic3_wait_for_timeout` calls `read_poll_timeout` on a caller-supplied handler until the handler stops returning `HINIC3_WAIT_PROCESS_WAITING`, maps an explicit error return to `-EIO`, and otherwise returns the polling result. `hinic3_cmdq_buf_swab32` swaps every 32-bit word in a buffer.

## Dependencies
It depends on Linux delay, DMA mapping, and iopoll helpers plus `hinic3_common.h`. The command buffer swapping helper depends on the kernel `swab32_array` utility.

## Integration Points
Aligned DMA memory is used by hinic3 hardware queues or tables that require stricter alignment than `dma_alloc_coherent` guarantees. The wait helper provides common polling semantics for hardware state transitions. Command queue users call the swab helper when preparing or consuming buffers whose firmware-visible dwords must be swapped.

## Risks
The allocation helper does not validate that `align` is nonzero or a power of two; callers must supply valid alignment. Pointer arithmetic on `void *` is a GNU C kernel extension and valid in this environment. `hinic3_cmdq_buf_swab32` silently ignores trailing bytes if `len` is not a multiple of four, so callers must pass dword-sized payloads.

## Test/Build Signals
Signals include successful hinic3 build, DMA allocations with expected aligned addresses, clean frees without DMA API warnings, hardware wait paths timing out or completing as expected, and command queue payloads accepted by firmware after dword swapping.
