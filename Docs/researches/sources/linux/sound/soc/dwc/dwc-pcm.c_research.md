# Research: sources/linux/sound/soc/dwc/dwc-pcm.c

## Purpose
This file implements the optional PIO PCM component for the DesignWare I2S driver. It moves stereo samples between ALSA runtime buffers and I2S FIFO registers from interrupt context when DMA is unavailable or when the main driver chooses PIO mode.

## Important APIs and Data Structures
`dw_pcm_hardware` declares the PCM constraints: interleaved mmap-capable block transfer, 32/44.1/48 kHz, S16_LE/S24_LE/S32_LE, two channels, fixed minimum period sizing, and a bounded continuous buffer.

Macro-generated transfer callbacks `dw_pcm_tx_16`, `dw_pcm_tx_32`, `dw_pcm_rx_16`, and `dw_pcm_rx_32` copy `fifo_th` stereo frames per interrupt between `runtime->dma_area` and `dev->l_reg`/`dev->r_reg`.

`dw_pcm_component` implements the ASoC component callbacks: open, close, hw_params, trigger, pointer, and pcm_new. Public functions `dw_pcm_push_tx()`, `dw_pcm_pop_rx()`, and `dw_pcm_register()` are consumed by `dwc-i2s.c`.

## Control Flow
Open installs hardware constraints and stores `struct dw_i2s_dev` in `runtime->private_data`. `hw_params` validates two-channel audio and selects 16-bit or 32-bit transfer callbacks; S24_LE uses the 32-bit transfer path.

Trigger start/resume/pause-release resets the software pointer and publishes the playback or capture substream via RCU. Trigger stop/suspend/pause-push clears the RCU pointer. The IRQ path in `dwc-i2s.c` calls `dw_pcm_push_tx()` or `dw_pcm_pop_rx()`, which delegate to `dw_pcm_transfer()`. Transfer checks whether the substream is still running, invokes the selected callback, updates the pointer with `cmpxchg`, and reports period elapsed when needed.

`pointer` returns the current software pointer if still within the buffer. `pcm_new` allocates a managed continuous DMA-style buffer even though transfers are CPU PIO.

## Dependencies
This file depends on `CONFIG_SND_DESIGNWARE_PCM`, `local.h`, Linux MMIO helpers, RCU, and ASoC/PCM core APIs. It relies on the main I2S driver to configure FIFO thresholds, FIFO register addresses, IRQs, and stream start/stop.

## Integration Points
`dwc-i2s.c` registers this component through `dw_pcm_register()` when an IRQ-backed PIO path is selected. Its push/pop functions are called directly from the I2S IRQ handler on TX FIFO empty and RX data available.

## Risks
PIO supports only two channels and depends on channel 0 interrupt service in the main driver. The generated transfer loops advance by `fifo_th` frames and assume the FIFO threshold matches interrupt behavior. Pointer updates use `cmpxchg`, but interrupt cadence and ALSA trigger ordering must keep RCU substream lifetime valid. S24_LE is transferred through 32-bit MMIO words, matching the main driver's broader 24/32-bit handling.

## Test and Build Signals
Build requires `CONFIG_SND_DESIGNWARE_PCM=y`. Runtime validation should show successful PIO component registration, two-channel stream open with allowed rates/formats, IRQ-driven pointer advancement, period elapsed callbacks, and clean stop/close without RCU use-after-free warnings.
