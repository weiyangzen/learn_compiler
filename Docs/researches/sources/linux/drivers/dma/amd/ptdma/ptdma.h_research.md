# Research: sources/linux/drivers/dma/amd/ptdma/ptdma.h

## Purpose
`ptdma.h` is the internal contract for PTDMA and the PTDMA-backed AE4DMA stack. It defines register offsets, queue constants, descriptor layouts, DMAengine-facing channel/descriptor wrappers, and exported helper prototypes.

## Important APIs/Data Structures
- Hardware constants:
  - queue register offsets such as `CMD_Q_TAIL_LO_BASE`, `CMD_Q_INTERRUPT_STATUS_BASE`
  - queue sizing and bit masks such as `CMD_Q_LEN`, `QUEUE_SIZE_VAL`, `SUPPORTED_INTERRUPTS`
  - `PT_PASSTHRU_BLOCKSIZE`, `MAX_CMD_QLEN`
- Core types:
  - `struct pt_passthru_engine`
  - `struct pt_cmd`
  - `struct pt_dma_desc`
  - `struct pt_dma_chan`
  - `struct pt_cmd_queue`
  - `struct pt_device`
  - `struct ptdma_desc`
  - `struct pt_dev_vdata`
- Inline helpers:
  - `pt_core_disable_queue_interrupts()`
  - `pt_core_enable_queue_interrupts()`

## Control Flow
- The header itself is mostly declarative, but it encodes the architecture used by the rest of the stack:
  - one `pt_device` owns queue state and DMAengine device state,
  - a `pt_cmd` is the generic asynchronous operation container,
  - `ptdma_desc` is the exact 8-word hardware command format,
  - `pt_dma_desc` wraps that request in `virt-dma` state for DMAengine exposure.

## Dependencies
- Kernel device, PCI, DMAengine, DMA pool, waitqueue, mutex, list, and `virt-dma` APIs.

## Integration Points
- All PTDMA source files include this header.
- AE4DMA includes it and embeds `struct pt_device`, which is why AE4 can reuse PTDMA dmaengine plumbing.

## Risks
- Queue and descriptor constants are tightly coupled to hardware expectations; off-by-one errors would corrupt queue addressing.
- Shared use by PTDMA and AE4 means header changes can have wider effects than the PTDMA name suggests.

## Test/Build Signals
- This is a compile-time dependency for the entire AMD PTDMA/AE4 stack.
- Runtime validation appears indirectly through successful queue programming and DMAengine operation.
