# Research: sources/linux/sound/soc/dwc/dwc-i2s.c

## Purpose
This file implements the Synopsys DesignWare I2S ASoC platform/CPU DAI driver. It configures the MMIO I2S block, exposes playback/capture capabilities derived from hardware component registers or platform data, supports DMA or optional IRQ-driven PIO PCM, handles TDM slot configuration, and includes StarFive JH7110 clock/reset integration.

## Important APIs and Data Structures
Core register access is through `i2s_write_reg()` and `i2s_read_reg()`. Runtime state is `struct dw_i2s_dev` from `local.h`.

ASoC operations are collected in `dw_i2s_dai_ops`: `startup`, `hw_params`, `prepare`, `trigger`, `set_fmt`, and `set_tdm_slot`, with `dw_i2s_dai_probe()` installing DMA data. The component driver is `dw_i2s_component`.

Hardware capability decoding uses `fifo_width[]`, `bus_widths[]`, `formats[]`, `dw_configure_dai()`, `dw_configure_dai_by_pd()`, and `dw_configure_dai_by_dt()`. Probe selects platform-data or device-tree configuration and registers either the PIO PCM component or generic DMAEngine PCM.

JH7110 support is represented by platform-data constants in the OF match table plus helper callbacks `jh7110_i2s_crg_master_init()`, `jh7110_i2s_crg_slave_init()`, `jh7110_i2srx_crg_init()`, and `jh7110_i2stx0_clk_cfg()`.

## Control Flow
Probe allocates driver and DAI state, maps MMIO, optionally runs platform-data init, deasserts resets, requests an optional IRQ, decodes hardware capabilities, obtains an I2S clock for master mode, registers the ASoC component/DAI, registers either PIO PCM when an IRQ is present on DT/JH7110 paths or DMAEngine PCM otherwise, then enables runtime PM.

`hw_params` maps PCM format to CCR and transfer-resolution values, validates channel count, configures channel registers, writes CCR, stores sample rate, and configures the clock either through a platform callback or by setting the I2S clock to sample-rate times data-width times two.

`trigger` increments/decrements the active stream count and calls `i2s_start()` or `i2s_stop()`. Start writes IER with optional TDM slots/frame offset, enables TX or RX, enables DMA unless PIO/JH7110, unmasks interrupts, and enables the core. Stop clears IRQs, disables TX/RX, disables DMA when used, masks IRQs, and disables the core when no streams remain.

The IRQ handler reads and clears per-channel interrupt status, services PIO TX-empty and RX-data interrupts for channel 0, and reports FIFO overruns. Format setup validates master/slave clock role against capability and supports I2S, left/right justified, DSP_A, and DSP_B. TDM setup requires 32-bit slots, equal TX/RX masks, nonzero mask, and up to 16 slots, then selects left/right slot registers from first/last mask bits.

## Dependencies
The driver depends on platform devices, MMIO, IRQs, clocks, resets, runtime PM, ASoC, DMAEngine PCM, optional OF matching, optional syscon/regmap for JH7110 RX, and the private definitions in `local.h`.

## Integration Points
It registers as platform driver `designware-i2s` and matches `snps,designware-i2s` plus three StarFive JH7110 compatibles. Machine drivers use it as a CPU DAI. `dwc-pcm.c` integrates through `dw_pcm_register()`, `dw_pcm_push_tx()`, and `dw_pcm_pop_rx()` when PIO mode is selected. DMA users integrate through `snd_soc_dai_init_dma_data()` and `devm_snd_dmaengine_pcm_register()`.

## Risks
The `active` stream count is manually incremented/decremented and assumes balanced trigger calls. PIO interrupt service supports only the first stereo channel. DMA FIFO-size expressions are sensitive to operator precedence and hardware word-size indexes. TDM slot configuration rejects many legal-looking combinations, including non-32-bit slots and different TX/RX masks. JH7110 clock/reset setup is specialized and uses platform-data-like OF match data.

## Test and Build Signals
Build should cover DT and non-DT paths, with and without `CONFIG_SND_DESIGNWARE_PCM`. Runtime signals include probe logs showing play/record/master/slave capability, successful clock/reset setup, PCM registration through DMA or PIO, valid stream starts/stops, IRQ handling in PIO mode, and suspend/resume restoring active stream channel configuration.
