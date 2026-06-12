# Research: sources/linux/drivers/dma/sf-pdma/sf-pdma.h

## Purpose
This header defines the register map, software state structures, and controller constants for the SiFive Platform DMA driver. It is the private contract shared by `sf-pdma.c` and the DMAengine/virt-dma infrastructure it builds on.

## Important APIs/Data Structures
- Register offset and bitfield macros describe the PDMA control, transfer-type, transfer-size, source/destination, status, and residue registers.
- `struct pdma_regs` stores per-channel MMIO pointers after probe computes them from the controller base plus `PDMA_CHAN_OFFSET`.
- `struct sf_pdma_desc` is the driver's virtual descriptor: transfer type, size, source/destination addresses, direction, back-pointer to the channel, and `virt_dma_desc`.
- `enum sf_pdma_pm_state` currently distinguishes `RUNNING` and `SUSPENDED`, although the implementation mostly keeps channels in running state.
- `struct sf_pdma_chan` stores virtual-channel state, current descriptor, config snapshot, address/attribute fields, tasklets, per-channel register table, and retry/error bookkeeping.
- `struct sf_pdma` is the top-level controller with a flexible array of channels and a global transfer-type policy field.

## Control Flow
- Probe in `sf-pdma.c` allocates `struct sf_pdma` with enough room for `n_chans` and fills `struct pdma_regs` for each channel using the macros defined here.
- Transfer submission programs `struct sf_pdma_desc` fields and writes them to the MMIO locations represented by `struct pdma_regs`.
- Completion and error handling update `struct sf_pdma_chan` state and tasklets based on the register bits and residue fields defined here.

## Dependencies
- Includes DMAengine, DMA direction, `dmaengine.h`, and `virt-dma.h`, showing that the driver is built as a DMAengine virtual-channel provider.
- Depends on the implementation file to bind these structures to platform resources and IRQ handlers.

## Integration Points
- This header is the single source of truth for PDMA register layout and channel/software state across the SiFive PDMA driver.
- Match-data quirks in `sf-pdma.c` manipulate policy fields such as strict ordering using the constants declared here.

## Risks
- Register definitions are hardware-specific and directly encoded; any IP revision drift would require synchronized updates here and in the implementation.
- `struct sf_pdma_chan` already contains fields for slave DMA style configuration that are only partially used, which can mislead maintainers about supported features.
- Flexible-array sizing in `struct sf_pdma` means allocation bugs in probe would immediately corrupt adjacent channel state.

## Test/Build Signals
- Build signal: `sf-pdma.c` cannot compile or operate correctly without these shared definitions.
- Runtime signal: mismatches here would surface as bad MMIO programming, wrong IRQ acknowledgement bits, broken residue accounting, or incorrect channel sizing.

