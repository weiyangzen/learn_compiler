# Research: sources/linux/drivers/dma/idma64.h

## Purpose
This header defines the iDMA64 register map, bitfields, linked-list descriptor formats, per-channel/per-device state, and accessor macros used by `idma64.c`.

## Important APIs/data structures
- Register offsets for channel, interrupt, and common controller registers such as `IDMA64_CH_*`, `IDMA64_RAW/STATUS/MASK/CLEAR`, `IDMA64_CFG`, and `IDMA64_CH_EN`.
- Control/config bitfield macros for CTL/CFG programming.
- `struct idma64_lli`: hardware linked-list item stored in DMA-coherent memory.
- `struct idma64_hw_desc`: software metadata per SG segment, including LLP DMA address and payload DMA address.
- `struct idma64_desc`: virt-dma descriptor wrapper with direction, hardware descriptor array, total length, and status.
- `struct idma64_chan`: `virt_dma_chan`, MMIO base, hardware config, DMA pool, and active descriptor.
- `struct idma64`: controller-wide DMAEngine object and channel table.
- `struct idma64_chip`: platform wrapper passed into `idma64_probe()`.
- Accessor macros/helpers: `channel_set_bit`, `channel_clear_bit`, `channel_readl`, `channel_writeq`, `dma_readl`, `dma_writel`, plus `to_idma64_desc`, `to_idma64_chan`, `to_idma64`.

## Control flow
- There is no runtime logic here, but the layout directly shapes the probe, submission, and IRQ code in [idma64.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idma64.c).
- The controller/channel accessor macros hide register naming and non-atomic 64-bit MMIO details from the C file.

## Dependencies
- Linux core device/IO/spinlock headers, `io-64-nonatomic-lo-hi.h`, and local `virt-dma.h`.
- Consumed by [idma64.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idma64.c).

## Integration points
- Defines the internal ABI between the platform wrapper, DMAEngine methods, and hardware descriptor construction.
- `struct idma64_chip` is the main integration seam between board/platform discovery and the transport-neutral DMA core.

## Risks
- Register and bitfield definitions must match hardware exactly; residue, pause, and interrupt-clear logic in `idma64.c` depend on them.
- `struct idma64_hw_desc` and `struct idma64_desc` separate user SG data from hardware LLP memory; misuse can desynchronize the two views.

## Test/build signals
- Successful compilation of [idma64.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idma64.c) is the primary signal.
- The header’s use of `lo_hi_readq/writeq` indicates it is prepared for 64-bit register access on 32-bit systems, which is a relevant portability signal during builds.
