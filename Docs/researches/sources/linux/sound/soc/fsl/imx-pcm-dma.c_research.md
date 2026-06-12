# Research: sources/linux/sound/soc/fsl/imx-pcm-dma.c

## Purpose
`imx-pcm-dma.c` registers an i.MX DMAengine PCM platform using legacy-compatible DMA filtering. It provides the DMA-backed PCM initialization path used by i.MX SSI and related drivers when `CONFIG_SND_SOC_IMX_PCM_DMA` is enabled.

## Important APIs/Data Structures
- `filter()` accepts only general-purpose i.MX DMA channels and stores caller parameters in `chan->private`.
- `imx_dmaengine_pcm_config` supplies `snd_dmaengine_pcm_prepare_slave_config` and the compatibility filter.
- Exported `imx_pcm_dma_init()` registers DMAengine PCM with `SND_DMAENGINE_PCM_FLAG_COMPAT`.

## Control Flow
Callers invoke `imx_pcm_dma_init()` during platform/DAI setup. The function allocates a mutable config, copies the static template, and passes it to `devm_snd_dmaengine_pcm_register()`. DMA channel matching later calls `filter()` to reject non-general-purpose channels.

## Dependencies
- Depends on the i.MX DMA API `imx_dma_is_general_purpose()`, DMAengine PCM helpers, and `imx-pcm.h`.
- Requires the device to provide usable DMA slave data through the ASoC DAI setup.

## Integration Points
- `imx-pcm.h` exposes this initializer to the SSI driver family.
- Registered PCM component supplies ALSA buffer operations while CPU DAIs provide DMA parameters.

## Risks
- The compatibility filter mutates `chan->private`, which is a legacy DMAengine pattern and must match DMA controller expectations.
- No hardware constraints are specified here; the DAI and DMAengine defaults must provide correct limits.

## Test/Build Signals
- Build requires `CONFIG_SND_SOC_IMX_PCM_DMA` and the i.MX DMA headers.
- Runtime signal is successful DMA channel allocation and PCM playback/capture through the registered DMAengine component.
- Failure modes include `-ENOMEM` on config allocation or registration errors from DMAengine PCM.
