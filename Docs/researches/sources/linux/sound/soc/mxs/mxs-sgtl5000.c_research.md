# Research: sources/linux/sound/soc/mxs/mxs-sgtl5000.c

## Purpose
This file implements the MXS SGTL5000 machine driver. It connects two SAIF controllers to one SGTL5000 codec for separate playback and capture links, configures codec/SAIF sysclks, supplies initial MCLK for codec initialization, and parses optional board routing.

## Important APIs/data structures
`mxs_sgtl5000_dai[]` contains `HiFi Tx` and `HiFi Rx` links using I2S, normal bit/frame polarity, and CPU/codec clock roles. `mxs_sgtl5000_hw_params()` computes MCLK as 512x rate except 96 kHz uses 256x, then calls `snd_soc_dai_set_sysclk()` on both codec and SAIF. DAPM widgets cover mic, line-in, headphone, line-out, and external speaker jacks.

## Control flow
Probe parses `saif-controllers` phandles 0 and 1 plus `audio-codec`, fills DAI link CPU/platform/codec nodes, starts an initial 44.1 kHz-derived MCLK from SAIF0 for codec I2C access, parses optional `audio-routing`, and registers the card. Remove releases the SAIF0 MCLK.

## Dependencies
Dependencies include OF phandles, ASoC card/link APIs, SGTL5000 codec definitions, and exported MXS SAIF MCLK helpers.

## Integration points
The OF compatible is `fsl,mxs-audio-sgtl5000`. It expects two SAIF controller nodes and an SGTL5000 codec node. It integrates with `mxs-saif.c` for DAI and MCLK services and `mxs-pcm.c` for PCM DMA.

## Risks
Probe requires both SAIF phandles and the codec phandle; missing any fails the card. Initial MCLK acquisition must be released on later registration/routing failures. The static global card/link data is mutated during probe, so multiple instances are not naturally isolated.

## Test/build signals
Build requires SGTL5000 codec support and MXS SAIF exports. Runtime validation should show separate playback/capture links, initial MCLK present for codec probe, audio-routing parsed when supplied, and MCLK released on driver removal.
