# Research: sources/linux/drivers/dma/txx9dmac.h

## Purpose
This header defines the TXx9 DMA controller hardware model and the driver’s shared software structures. It is the contract between `txx9dmac.c`, platform data, and the underlying register layout, including endian handling, 32-bit versus 64-bit register packing, descriptor format selection, and channel/controller bookkeeping.

## Important APIs/data structures
- Register layout structs: `struct txx9dmac_cregs`, `struct txx9dmac_cregs32`, `struct txx9dmac_regs`, and `struct txx9dmac_regs32`.
- Driver state structs: `struct txx9dmac_chan`, `struct txx9dmac_dev`, and `struct txx9dmac_desc`.
- Hardware descriptor representations: `struct txx9dmac_hwdesc` and `struct txx9dmac_hwdesc32`, or aliases to full channel-register structs when simple-chain mode is not used.
- Capability and portability helpers:
  - `txx9_dma_have_SMPCHN()` decides whether SMP chain support exists.
  - `__is_dmac64()` / `is_dmac64()` choose register width behavior.
  - `TXX9_DMA_REG32(name)` normalizes 32-bit register placement under endianness differences.
- Descriptor-control helpers such as `txx9dmac_desc_set_INTENT()`, `txx9dmac_chan_set_SMPCHN()`, and `txx9dmac_desc_set_nosimple()` abstract feature differences between simple-chain and non-simple-chain hardware.

## Control flow
This file does not execute control flow directly, but it strongly shapes runtime behavior. Channel allocation in `txx9dmac.c` depends on `struct txx9dmac_chan` list heads and spinlock layout. Descriptor preparation writes either the simple-chain descriptor subset or a fuller non-simple-chain record depending on compile-time feature selection. Interrupt and start logic consume bit definitions from `CCR`, `CSR`, and `MCR` masks defined here. Endianness and addressing helpers decide which access path runtime code must use to write `CHAR`, `SAR`, `DAR`, and related registers.

## Dependencies
- Linux DMAengine core types.
- Architecture header `<asm/txx9/dmac.h>` for base controller constants like channel counts.
- Build-time configuration symbols such as `CONFIG_MACH_TX49XX`, `CONFIG_32BIT`, and `CONFIG_PHYS_ADDR_T_64BIT`.

## Integration points
- Shared by the TXx9 DMA driver implementation and any platform code that must understand channel/controller object layout indirectly through platform data expectations.
- Encodes design assumptions noted in the file header: one FIFO is effectively reserved for a dedicated memcpy channel, while other channels are treated as private slave DMA channels.

## Risks
- Much of the behavior is configuration-sensitive. A wrong build-time combination for endianness, 32-bit/64-bit physical addresses, or TX49XX support changes register packing and descriptor layout.
- Several helpers are no-ops under one hardware mode and meaningful under another, so callers must understand whether the target hardware uses simple-chain or non-simple-chain semantics.
- The public/private channel split is design-policy embedded in comments and structure usage rather than enforced by a standalone abstraction.

## Test/build signals
- Build signal: this header is the source of most compile-time specialization for the TXx9 DMA driver; misconfiguration would typically show up as runtime register misprogramming rather than compile errors.
- Structural signal: the presence of separate 32-bit and 64-bit register/descriptor structs indicates the main code should be reviewed for paired accessors whenever hardware width assumptions change.
