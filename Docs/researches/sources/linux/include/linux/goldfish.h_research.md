# Research: sources/linux/include/linux/goldfish.h

## Purpose
This header provides helper functions for the Goldfish virtual platform to write host-visible pointers and DMA addresses through split 32-bit I/O registers.

## Important APIs/Data Structures
The public helpers are `gf_write_ptr()` and `gf_write_dma_addr()`. The I/O accessors `gf_ioread32` and `gf_iowrite32` default to `ioread32` and `iowrite32` unless overridden before inclusion.

## Control Flow
`gf_write_ptr()` casts a pointer to `unsigned long`, writes the low 32 bits to the low register, and on 64-bit kernels writes the upper 32 bits to the high register. `gf_write_dma_addr()` performs the same split for `dma_addr_t`, writing the high half only when the architecture uses 64-bit DMA addresses.

## Dependencies
The header depends on kernel bit helpers for lower and upper halves, I/O memory accessors, `dma_addr_t`, and Kconfig symbols for 64-bit CPU and DMA address width.

## Integration Points
Goldfish platform drivers use these helpers when programming device registers that receive pointer or DMA address values as two 32-bit ports.

## Risks
The helpers assume the target device register ordering is low word then high word and that the high port is meaningful only for the relevant width. Passing non-DMA-safe kernel pointers to firmware or devices would be incorrect unless the Goldfish interface explicitly expects them.

## Test/Build Signals
Build signals include 32-bit, 64-bit, 32-bit-DMA, and 64-bit-DMA configurations. Runtime signals include devices receiving correct low/high address halves and custom `gf_iowrite32` overrides being honored.
