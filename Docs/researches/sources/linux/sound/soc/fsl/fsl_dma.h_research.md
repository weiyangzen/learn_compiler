# Research: sources/linux/sound/soc/fsl/fsl_dma.h

## Purpose

This header defines the Freescale Elo DMA register layout, mode/status/attribute bit masks, address helper macros, and packed descriptor structures used by the legacy SSI PCM DMA driver in `fsl_dma.c`.

## Important APIs and Data Structures

- `struct ccsr_dma` and nested `struct ccsr_dma_channel` model the controller MMIO layout, including mode/status, current/next link descriptor addresses, source/destination attributes, source/destination addresses, byte count, list descriptors, stride registers, and global status.
- `CCSR_DMA_MR_*` macros define mode register fields for bandwidth count, external master pause/start, address hold sizes, hold enables, interrupts, transfer enable, software chaining, abort, and status controls.
- `CCSR_DMA_SR_*` macros define status bits for transmit errors, channel halt, programming errors, end-of-link/list interrupts, current-buffer status, and end-of-segment interrupt.
- `CCSR_DMA_ECLNDAR_ADDR()` and `CCSR_DMA_CLNDAR_ADDR()` split descriptor addresses for 36-bit addressing support.
- `CCSR_DMA_ATR_*` macros define source/destination attribute bits including snoop/no-snoop and extended address bits.
- `struct fsl_dma_list_descriptor` describes an aligned 32-byte list descriptor.
- `struct fsl_dma_link_descriptor` describes an aligned 32-byte link descriptor consumed by chaining mode.

## Control Flow

The header has no executable flow. `fsl_dma.c` uses the register struct for big-endian MMIO access, programs mode/status fields during open/hw_params/hw_free, fills link descriptors for ALSA periods, and updates descriptor addresses as interrupts complete periods.

## Dependencies

The header assumes Linux integer types, big-endian annotated types, `ilog2()`, and DMA address types are available through including files. Descriptor layout depends on packed, 32-byte alignment attributes matching the hardware manual.

## Integration Points

- `fsl_dma.c` maps a DMA channel node to `struct ccsr_dma_channel __iomem *` and writes these fields directly.
- Link descriptors are allocated as the first field in `struct fsl_dma_private` to preserve alignment for hardware access.
- Address helper macros integrate with 36-bit DMA masks configured by `fsl_dma_new()`.

## Risks

- Any change to struct layout, packing, or alignment can make descriptors unreadable by hardware.
- Mode register helper `CCSR_DMA_MR_BWC(x)` uses `ilog2(x)` and assumes callers pass a valid power-of-two-like bandwidth count.
- Extended address masks are narrow; platforms with address widths beyond the represented 36-bit scheme would need a different descriptor/register model.
- Endianness annotations must match `in_be32()`/`out_be32()` use in the C file.

## Test and Build Signals

- Header edits should be built with `fsl_dma.c` and tested on paths that program link descriptors and 36-bit addresses.
- Runtime validation should include descriptor chaining, end-of-segment interrupts, snoop/no-snoop attributes, and DMA stop/reset register clearing.
