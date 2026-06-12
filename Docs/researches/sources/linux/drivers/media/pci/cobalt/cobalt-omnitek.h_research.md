# Research: sources/linux/drivers/media/pci/cobalt/cobalt-omnitek.h

## Purpose
Declares the Omnitek SG-DMA descriptor format and helper API used by Cobalt V4L2 streaming and IRQ code.

## Important APIs/Data Structures
`struct sg_dma_descriptor` contains low/high PCI address, local address, next low/high descriptor pointer, byte count, and reserved words. Prototypes cover DMA init/start/abort/done and descriptor allocation, creation, chaining, loopback, end-of-chain, and interrupt toggling.

## Control Flow
No executable flow exists in the header. It defines the contract used by VB2 buffer setup and stream start/stop paths.

## Dependencies
Includes Linux scatterlist support and `cobalt-driver.h` for Cobalt and stream types.

## Integration Points
Used mainly by `cobalt-v4l2.c`, with hardware initialization from `cobalt-driver.c` and DMA completion observations in `cobalt-irq.c`.

## Risks
The descriptor structure must match the hardware layout exactly; field order or width changes would break DMA. The API exposes low-level descriptor mutation, so callers must observe the correct state machine.

## Test/Build Signals
Build validates type availability across Cobalt objects. Runtime validation is successful DMA streaming and interrupt generation with descriptor chains produced through this API.
