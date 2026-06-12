# Research: sources/linux/sound/soc/pxa/pxa2xx-pcm.c

## Purpose
This file registers a generic PXA2xx PCM platform component backed by the PXA2xx audio DMA helper library.

## Important APIs/data structures
`pxa2xx_soc_platform` assigns component PCM callbacks: pcm_new, open, close, hw_params, prepare, trigger, and pointer. The platform probe registers this component without DAIs.

## Control flow
The `pxa-pcm-audio` platform driver calls `devm_snd_soc_register_component()` during probe. All PCM operations are delegated to `pxa2xx_soc_pcm_*` functions from the shared PXA2xx library.

## Dependencies
Dependencies include ASoC core, PXA2xx library callbacks, dmaengine headers, OF headers, and platform-device support.

## Integration points
Machine drivers such as Spitz reference component/platform name `pxa-pcm-audio`. CPU DAI drivers can also embed the same callbacks directly in their components.

## Risks
This component registers no DAIs, so it is only useful as a PCM platform endpoint in DAI links. Runtime behavior depends entirely on the external PXA2xx library callbacks.

## Test/build signals
Build should produce module alias `platform:pxa-pcm-audio`. Runtime validation is successful component registration and use by machine links that specify `COMP_PLATFORM("pxa-pcm-audio")`.
