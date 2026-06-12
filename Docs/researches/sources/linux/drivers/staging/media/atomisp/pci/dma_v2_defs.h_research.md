# Research: sources/linux/drivers/staging/media/atomisp/pci/dma_v2_defs.h

## Purpose
This header is the DMA v2 bitfield and command-ID contract: it defines command word fields, packing/setup fields, parameter IDs, command opcodes, and slave-address-map selectors.

## Important APIs/data structures
macros/register constants `_dma_v2_defs_h`, `_DMA_V2_NUM_CHANNELS_ID`, `_DMA_V2_CONNECTIONS_ID`, `_DMA_V2_DEV_ELEM_WIDTHS_ID`, `_DMA_V2_DEV_FIFO_DEPTH_ID`, `_DMA_V2_DEV_FIFO_RD_LAT_ID`, `_DMA_V2_DEV_FIFO_LAT_BYPASS_ID`, `_DMA_V2_DEV_NO_BURST_ID`, `_DMA_V2_DEV_RD_ACCEPT_ID`, `_DMA_V2_DEV_SRMD_ID`, and 137 more

## Control flow
There is no executable control flow. `dma_global.h` consumes these constants to pack command tokens that firmware sends with `OP_std_snd()` and host code uses register selectors for device-info programming.

## Dependencies
the surrounding AtomISP CSS include tree and hardware register definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The token layout mixes command, channel, parameter, width, height, and extension fields. Any width/index drift breaks command decoding in DMA hardware or firmware.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
