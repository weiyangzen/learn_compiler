# Research: sources/linux/sound/soc/fsl/fsl_aud2htx.h

## Purpose

This header defines AUD2HTX PCM format support, register offsets, bit masks, watermark constants, DMA burst sizing, and the private driver structure shared by the AUD2HTX implementation.

## Important APIs and Data Structures

- `FSL_AUD2HTX_FORMATS` advertises S24_LE, S32_LE, and IEC958 subframe playback formats.
- Register offsets cover control, extended control, write FIFO, status, unmasked/masked IRQ flags, and IRQ mask registers.
- `AUD2HTX_CTRL_EN` and `AUD2HTX_CTRE_DE` are the main enable and DMA-enable bits toggled on trigger.
- Extended control masks define DMA threshold selection and low/high watermark fields.
- IRQ masks cover high watermark, low watermark, and overflow conditions.
- `AUD2HTX_FIFO_DEPTH`, `AUD2HTX_WTMK_LOW`, `AUD2HTX_WTMK_HIGH`, and `AUD2HTX_MAXBURST` define FIFO and DMA tuning constants.
- `struct fsl_aud2htx` stores the platform device, regmap, bus clock, and DMAengine DAI DMA data for RX/TX.

## Control Flow

The header has no standalone execution. `fsl_aud2htx.c` uses the register definitions to configure watermarks and interrupts in DAI probe, uses enable bits in trigger, uses the write register offset as the DMA destination, and uses the private struct as platform driver state.

## Dependencies

The header expects kernel `BIT()` and ASoC/DMAengine types to be available through including source files. The format mask depends on ALSA PCM format bit definitions. The private struct references `struct platform_device`, `struct regmap`, `struct clk`, and `struct snd_dmaengine_dai_dma_data`.

## Integration Points

- The DAI driver in `fsl_aud2htx.c` reads `FSL_AUD2HTX_FORMATS` for advertised playback formats.
- Regmap callbacks use the register offsets to define access policy.
- DMAengine setup uses `AUD2HTX_WR` and `AUD2HTX_MAXBURST`.
- Runtime PM uses `bus_clk` from `struct fsl_aud2htx`.

## Risks

- Watermark constants and maxburst must stay consistent; if maxburst exceeds effective FIFO behavior, DMA underrun/overflow behavior can appear.
- The `AUD2HTX_CTRE_DT_SHIFT` starts immediately after `DE`; changes to threshold field layout must preserve the DMA-enable bit.
- Adding capture support would require more than filling `dma_params_rx`; the current DAI and hardware flow are playback-only.

## Test and Build Signals

- Header edits should be compiled with `fsl_aud2htx.c` to catch missing type or macro dependencies.
- Runtime validation should confirm register writes affect the intended fields by observing trigger enable/disable and watermark-generated DMA requests.
