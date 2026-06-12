# Research: sources/linux/sound/soc/samsung/pcm.c

## Purpose
This file implements the Samsung S3C PCM controller ASoC CPU DAI driver for two controller instances. It supports 16-bit stereo playback/capture over DMA, clock source/divider configuration, DSP_A/DSP_B format selection, and runtime registration with Samsung dmaengine glue.

## Important APIs/data structures
`struct s3c_pcm_info` stores lock, device, register base, frame-sync clock ratio, idle clock policy, peripheral/audio clocks, and DMA metadata. Static arrays `s3c_pcm_stereo_out`, `s3c_pcm_stereo_in`, and `s3c_pcm[2]` provide per-instance state. DAI ops include trigger, hw_params, set_fmt, set_clkdiv, set_sysclk, and probe.

## Control flow
Probe validates `pdev->id`, runs optional platform GPIO config, initializes per-instance state, maps MMIO, gets/enables `audio-bus` and `pcm` clocks, fills DMA FIFO addresses and optional platform filter data, registers dmaengine PCM, enables runtime PM, and registers the selected DAI. `hw_params` accepts only 16-bit samples, chooses clock source, computes SCLK and sync dividers from `sclk_per_fs` and sample rate, and writes `S3C_PCM_CLKCTL`. Trigger toggles TX or RX DMA/FIFO/controller bits under lock. Format setup supports master mode, IB_NF clocking, gated/continuous clock, and DSP_A/B MSB-after-FSYNC behavior.

## Dependencies
Dependencies include ASoC, PCM params, clocks, MMIO, runtime PM, platform data, `dma.h`, and public clock/divider IDs in `pcm.h`.

## Integration points
The platform driver name is `samsung-pcm`. Machine drivers refer to `samsung-pcm.0` or `.1` and call `snd_soc_dai_set_sysclk`/`set_clkdiv` with IDs from `pcm.h`.

## Risks
Only two platform IDs are valid. The TX/RX disable paths appear to set `SERCLK_EN` when idle clocks are disabled, a detail worth hardware validation. Clock divider math has no zero-rate guard and assumes the selected source can generate a usable ratio. Static global state limits multi-instance scaling beyond two IDs.

## Test/build signals
Build requires `CONFIG_SND_SAMSUNG_PCM`. Runtime signals include successful DAI registration for valid IDs, DMA channel acquisition, 16-bit stereo playback/capture, correct DSP_A/B framing, and stable clock output according to gated/continuous mode.
