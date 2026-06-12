# Research: sources/linux/drivers/staging/octeon/ethernet-mem.c

## Purpose
Allocates and frees memory for Octeon FPA hardware pools, using skbs for packet buffers and raw aligned memory for other pools.

## Important APIs/Data Structures
Exports `cvm_oct_mem_fill_fpa()` and `cvm_oct_mem_empty_fpa()`. Internal helpers manage skb-backed packet pools and kmalloc-backed generic pools. Packet skbs store a back-pointer immediately before the aligned data area.

## Control Flow
Fill operations allocate buffers, align them to 128-byte FPA constraints, save the original owner pointer, and free the aligned address into the FPA pool. Empty operations repeatedly allocate from the FPA pool, recover the original skb or kmalloc pointer, and free it back to Linux. Warnings report too many or missing buffers compared with expected element counts.

## Dependencies
Depends on SKB allocation/free APIs, `kmalloc`/`kfree`, physical/virtual conversion helpers, and CVMX FPA allocation/free operations.

## Integration Points
`ethernet.c` fills pools during probe and empties them during remove. RX refill uses `cvm_oct_mem_fill_fpa()` to replace packet buffers consumed by hardware.

## Risks
The hidden owner pointer and alignment math must match TX/RX assumptions. Pool count mismatches can indicate leaked hardware buffers or double-free-like ownership problems. GFP_ATOMIC allocation can fail under pressure.

## Test/Build Signals
Probe should populate packet, WQE, and output pools. Remove should drain them without missing/extra buffer warnings after RX/TX stress.
