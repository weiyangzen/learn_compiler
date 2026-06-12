# Research: sources/linux/sound/soc/mxs/mxs-saif.c

## Purpose
This file implements the Freescale MXS SAIF CPU DAI driver. It manages SAIF register programming, master/slave clock relationships between two SAIF blocks, MCLK export, DMA PCM registration, FIFO error IRQ handling, and playback/capture trigger sequencing.

## Important APIs/data structures
Global `mxs_saif[2]` tracks the two hardware instances. Exported APIs `mxs_saif_get_mclk()` and `mxs_saif_put_mclk()` let machine drivers temporarily supply codec MCLK. `mxs_saif_dai_ops` includes startup, shutdown, trigger, prepare, hw_params, set_sysclk, and set_fmt. `struct mxs_saif` in the header stores clocks, MMIO base, master ID, rate, error counts, and running state.

## Control flow
Probe obtains the SAIF alias ID, resolves optional `fsl,saif-master`, maps registers, requests IRQ, optionally registers an MCLK divider for SAIF0, registers the DAI component, and registers the MXS PCM platform. Startup clears reset/clock gate and prepares the clock. `hw_params` programs the master SAIF clock for the requested sample rate and MCLK ratio, handles EXTMASTER slave clocks, and writes word length plus TX/RX mode. Trigger enables clocks and `RUN` bits on start, primes the FIFO by reading or writing SAIF_DATA twice, and disables clocks/RUN bits after waiting one sample interval on stop.

## Dependencies
The driver depends on OF aliases/phandles, common clock, MMIO raw register access, IRQ handling, ASoC DAI APIs, and `mxs_pcm_platform_register()`.

## Integration points
The OF compatible is `fsl,imx28-saif`. Machine drivers such as `mxs-sgtl5000.c` configure the DAI format and request MCLK via exported SAIF APIs. The driver registers a clock provider named `mxs_saif_mclk` for SAIF0.

## Risks
The source file as listed contains a duplicated nested `if (substream->stream == SNDRV_PCM_STREAM_PLAYBACK) {` in `mxs_saif_trigger()`, which is a build-risk signal unless balanced elsewhere in the exact source snapshot. Clock sharing requires both SAIFs using the same rate when a master is already ongoing. MCLK ratio validation is strict and returns `-EINVAL` for unsupported 384x/512x subrates.

## Test/build signals
Build should validate syntax around the trigger block, exported MCLK symbols, and linkage to `mxs-pcm.c`. Runtime tests should cover SAIF0 master playback, SAIF1 slave capture, SGTL5000 MCLK enable/disable, FIFO underrun/overrun IRQs, and rate-change rejection while the master is active.
