# Research: sources/linux/sound/soc/sof/sof-utils.h

## Purpose
This header declares generic SOF utility helpers shared with other SOF code.

## Important APIs/Data Structures
It forward declares `struct snd_dma_buffer` and `struct device`, and declares `snd_sof_create_page_table`.

## Control Flow
No executable control flow is present. The implementation in `sof-utils.c` performs page-table packing for DMA buffers.

## Dependencies
The declaration depends on ALSA DMA buffer types and Linux device types.

## Integration Points
SOF stream code includes this header when it needs to build firmware-visible host page tables.

## Risks
The header only exposes the helper signature, so callers must know the expected page-table buffer size and firmware packing format.

## Test/Build Signals
Compile coverage comes from any SOF stream implementation that includes this header. Runtime signals are valid SOF page tables and working stream DMA.
