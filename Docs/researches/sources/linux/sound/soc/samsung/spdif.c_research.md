# Research: sources/linux/sound/soc/samsung/spdif.c

## Purpose
This file implements the Samsung S/PDIF controller ASoC CPU DAI driver. It supports two-channel 16-bit playback at 32, 44.1, 48, and 96 kHz using dmaengine playback and internal/external MCLK selection.

## Important APIs/data structures
`struct samsung_spdif_info` stores lock, device, registers, current clock rate, pclk/sclk, saved suspend registers, and playback DMA data. Static `spdif_stereo_out` and global `spdif_info` hold DMA/controller state. DAI ops include `spdif_set_sysclk`, `spdif_trigger`, `spdif_hw_params`, and `spdif_shutdown`; component PM callbacks save/restore registers when enabled.

## Control flow
Probe gets platform data, validates MMIO, optionally configures GPIOs, initializes global state, gets/enables `spdif` and `sclk_spdif` clocks, maps registers, prepares playback DMA at `DATA_OUTBUF`, registers dmaengine PCM, stores driver data, and registers the component/DAI. `set_sysclk` selects internal or external MCLK and records the rate. `hw_params` accepts playback only, assigns DMA data, programs FIFO threshold/user data/PCM mode, validates 16-bit width, computes supported 256/384/512fs ratio, writes sample-frequency/category/copyright channel status, and commits registers. Trigger toggles S/PDIF power. Shutdown resets and powers off.

## Dependencies
Dependencies include ASoC, dmaengine helper, platform data, clocks, MMIO, PCM params, `dma.h`, and clock IDs from `spdif.h`.

## Integration points
The platform driver name is `samsung-spdif`; SMDK machine code uses this CPU/platform component and calls `SND_SOC_SPDIF_INT_MCLK`.

## Risks
The controller state is global, so multiple instances are unsafe. `spdif_suspend` initializes a local `con` from `saved_con` before saving current registers, then writes reset using the old value. Only 16-bit playback is supported despite hardware width macros for more. Missing `set_sysclk` leaves `clk_rate` at zero and causes invalid ratio.

## Test/build signals
Build requires `CONFIG_SND_SAMSUNG_SPDIF`. Runtime signals include successful clock enable, DMA registration, playback at supported rates, correct channel-status bits on a receiver, and suspend/resume preserving registers.
