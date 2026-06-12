# Research: sources/linux/sound/soc/dwc/local.h

## Purpose
This private header centralizes DesignWare I2S register offsets, bit fields, hardware-parameter decoding macros, DMA/PIO shared state, and conditional PIO helper prototypes.

## Important APIs and Data Structures
Register macros define common control registers (`IER`, `IRER`, `ITER`, `CER`, FIFO resets), per-channel register address helpers (`LRBR_LTHR`, `RER`, `TER`, `ISR`, `IMR`, FIFO config), component parameter registers, and DMA control registers.

Bit helpers decode component parameter registers, including enabled TX/RX blocks, master/slave mode, FIFO depth, APB width, channel count, and word sizes. `COMP_MAX_WORDSIZE` and `COMP_MAX_DATA_WIDTH` bound lookup tables in `dwc-i2s.c`.

`union dw_i2s_snd_dma_data` lets the driver store either platform-data DMA descriptors or DMAEngine DAI DMA data. `struct dw_i2s_dev` is the shared device state for the DAI and optional PIO PCM path, including MMIO base, clock/reset, capabilities, FIFO threshold, DMA config, clock callback, TDM configuration, RCU-protected substream pointers, transfer callbacks, and software pointers.

## Control Flow
The header itself has no runtime control flow. Its conditional section exposes real `dw_pcm_push_tx()`, `dw_pcm_pop_rx()`, and `dw_pcm_register()` when `CONFIG_SND_DESIGNWARE_PCM` is enabled; otherwise it provides inert transfer helpers and a registration stub returning `-EINVAL`.

## Dependencies
The header depends on Linux clock/device/types headers, ASoC DMAEngine PCM, PCM, and `sound/designware_i2s.h`. It is consumed by both `dwc-i2s.c` and `dwc-pcm.c`.

## Integration Points
`dwc-i2s.c` uses the register definitions, `struct dw_i2s_dev`, capability fields, DMA union, and PIO prototypes/stubs. `dwc-pcm.c` uses the same state to transfer samples through the I2S FIFO and maintain RCU-protected stream pointers.

## Risks
Several register helpers assume up to four stereo channel register blocks. PIO state is embedded in the common device struct even when the PIO extension is disabled. TDM fields (`tdm_slots`, `tdm_mask`, `l_reg`, `r_reg`) are shared with PIO transfer code, so invalid TDM configuration can affect FIFO register selection.

## Test and Build Signals
Build signals include clean compilation with and without `CONFIG_SND_DESIGNWARE_PCM`. Runtime validation should confirm that decoded component parameters produce correct channel, format, FIFO, and DMA settings in `dwc-i2s.c`, and that PIO stubs are not called on DMA-only builds.
