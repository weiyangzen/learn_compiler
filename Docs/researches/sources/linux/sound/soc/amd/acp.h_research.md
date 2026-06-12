# Research: sources/linux/sound/soc/amd/acp.h

## Purpose
This header defines register constants, DMA descriptor layout, stream-private structures, platform-data structures, and global symbols for the legacy AMD ACP PCM DMA driver and machine-driver interface.

## Important APIs and Data Structures
- Register and address constants cover ACP SRAM banks, aperture windows, tile masks, DMA channels, descriptor indices, I2S instances, capture channels, and 16-bit resolution enable bits.
- `enum acp_dma_priority_level`, tile enums, and DMA attribute enums encode hardware programming values.
- `struct audio_substream_data` stores all per-stream DMA configuration and accounting needed by `acp-pcm-dma.c`.
- `struct audio_drv_data` stores active playback/capture substreams per I2S instance, MMIO base, ASIC type, and delay.
- `struct acp_platform_info` is platform data passed from machine drivers to the DMA platform to select playback and capture I2S instances.
- `union acp_dma_count` provides split high/low and 64-bit byte-count views.
- `acp_dma_dscr_transfer_t` describes one ACP DMA descriptor.
- `extern bool acp_bt_uart_enable` is shared across ACP code.

## Control Flow
The header has no executable control flow. Its constants and structures are consumed by the ACP DMA driver to compute page-table, descriptor, byte-count, and channel programming for playback and capture.

## Dependencies
It includes generated ACP 2.2 register definition headers and expects kernel DMA, MMIO, and ALSA types through including sources.

## Integration Points
Legacy machine drivers use `struct acp_platform_info` to tell `acp-pcm-dma.c` which ACP I2S instance is wired for each link. The DMA driver uses the descriptor and register constants to program ACP hardware.

## Risks
This header is a hardware contract. Changing numeric constants or structure fields can break DMA programming across multiple ACP machine drivers. Some constants are reused for different ASIC variants and I2S instances, so maintainers must preserve variant-specific meanings.

## Test and Build Signals
Compile coverage comes from `acp-pcm-dma.c` and AMD machine drivers. Runtime validation is correct DMA channel selection, byte-count reporting, and playback/capture operation on Carrizo/Stoney ACP platforms.
