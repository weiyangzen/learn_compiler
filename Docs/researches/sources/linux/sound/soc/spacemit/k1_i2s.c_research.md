# Research: sources/linux/sound/soc/spacemit/k1_i2s.c

## Purpose
This file implements the SpacemiT K1 I2S CPU DAI with DMAengine PCM support.

## Important APIs/Data Structures
`struct spacemit_i2s_dev` stores device, MMIO base, reset control, clocks, DMA data, playback/capture presence, DAI format, and start count. Register masks configure SSCR, FIFO thresholds, PSP framing, and receive-without-transmit mode. `spacemit_dmaengine_pcm_config` provides fixed PCM hardware constraints and DMA channel names `tx`/`rx`.

## Control Flow
Probe enables required clocks, maps registers, gets reset, determines playback/capture from `dma-names`, duplicates the DAI template, registers the component, and registers DMAengine PCM. DAI probe deasserts reset, initializes registers, and assigns DMA data. Startup constrains channels and formats based on I2S versus DSP_A/DSP_B. `hw_params` selects data width, DMA bus width, BCLK and SSPA clock rates. `set_fmt` programs frame sync width/timing. Trigger reference-counts starts so shared playback/capture only enable SSCR_SSE on first start and disable on last stop.

## Dependencies
It depends on OF platform probing, clock/reset frameworks, MMIO, ASoC DAI APIs, DMAengine PCM, and `dma-names` properties.

## Integration Points
OF compatible is `spacemit,k1-i2s`. It connects to codecs through machine-card DAI links and to DMA channels named `tx` and `rx`.

## Risks
The advertised hardware rate max in `spacemit_pcm_hardware` uses `SNDRV_PCM_RATE_192000` as a numeric rate value, which is suspicious because it is a bitmask macro. The inspected source also contains a duplicated `spacemit_i2s_trigger` function signature, which is a syntax-level build failure until corrected.

## Test/Build Signals
Build with `CONFIG_SND_SOC_K1_I2S`. Runtime tests should cover I2S and DSP modes, playback-only/capture-only DTs, simultaneous streams, clock-rate programming, and reset assert on DAI remove.
