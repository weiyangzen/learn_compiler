# Research: sources/linux/sound/soc/fsl/fsl_aud2htx.c

## Purpose

This file implements the NXP AUD2HTX ASoC DAI driver. AUD2HTX is exposed as a playback-only CPU DAI backed by DMAengine, with register programming for FIFO watermarks, DMA request behavior, runtime PM, and regmap caching.

## Important APIs and Data Structures

- `fsl_aud2htx_trigger()` enables/disables the AUD2HTX core and DMA engine bits for start/stop style PCM trigger commands.
- `fsl_aud2htx_dai_probe()` initializes DMA request thresholding, masks interrupts, sets low/high watermarks, and attaches DMA data to the DAI.
- `fsl_aud2htx_dai` defines playback stream name `CPU-Playback`, 1 to 8 channels, selected common rates up to 192 kHz, and `FSL_AUD2HTX_FORMATS`.
- `fsl_aud2htx_component` is a minimal ASoC component with legacy DAI naming.
- Regmap callbacks define readable, writable, and volatile AUD2HTX registers.
- `fsl_aud2htx_probe()` maps registers, initializes regmap, requests IRQ, obtains the bus clock, fills TX DMA parameters, registers DMAengine PCM, and registers the DAI/component.
- Runtime PM callbacks enable/disable `bus_clk` and synchronize regcache.

## Control Flow

Probe allocates `struct fsl_aud2htx`, maps the MMIO resource, creates a regmap, requests the platform IRQ, gets the `bus` clock, configures TX DMA data to the `AUD2HTX_WR` register, enables runtime PM with cache-only regmap state, registers the DMAengine PCM platform first, and then registers the ASoC component/DAI. DAI probe programs watermark and interrupt mask registers and initializes DMA data. PCM trigger turns hardware and DMA-enable bits on or off. Runtime resume enables the bus clock and syncs regcache; suspend caches registers and disables the clock.

## Dependencies

The file depends on clk, DMAengine PCM, ASoC DAI/component APIs, regmap, runtime PM, platform resources, IRQ APIs, and local definitions in `fsl_aud2htx.h`. It also includes `imx-pcm.h`, though the visible logic primarily uses generic DMAengine PCM registration.

## Integration Points

- Device-tree compatible `fsl,imx8mp-aud2htx` binds the platform driver.
- DMAengine clients use channel name `tx`, maxburst `AUD2HTX_MAXBURST`, and address `resource.start + AUD2HTX_WR`.
- ASoC machine or graph cards connect to the `CPU-Playback` stream.
- Runtime PM is tied to both system sleep and regular device-idle transitions.

## Risks

- The IRQ handler currently only returns `IRQ_HANDLED`; interrupt masking in DAI probe is important to avoid unhandled status accumulation.
- Only TX DMA parameters are filled, while `snd_soc_dai_init_dma_data()` receives both TX and RX storage. Capture is not advertised, so RX must remain unused.
- Probe enables runtime PM and puts regmap into cache-only state without forcing an initial runtime resume; callers must rely on PM activation before register access.
- Error paths after `devm_snd_dmaengine_pcm_register()` disable runtime PM manually, but devm resources remain registered until device teardown.

## Test and Build Signals

- Build should include `fsl_aud2htx.h` and DMAengine PCM support.
- Runtime tests should verify playback start/stop, pause/resume, supported formats including IEC958 subframes, DMA request generation at configured watermarks, and suspend/resume restoration.
- Watch for `failed to pcm register`, `failed to register ASoC DAI`, clock acquisition errors, and IRQ request failures.
