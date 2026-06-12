# Research: sources/linux/sound/soc/ti/omap-hdmi.c

## Purpose
This driver exposes OMAP HDMI audio as an ASoC card and CPU DAI backed by DSS HDMI audio operations and sDMA. It handles playback startup/configuration/trigger/shutdown, builds IEC-60958 channel status and CEA-861 audio infoframes, and aborts playback when the display side reports HDMI disable.

## Important APIs/Data Structures
`struct hdmi_audio_data` stores the card, DSS operation callbacks, DSS device, DMA metadata, IEC/CEA config buffers, and current stream protected by a mutex. `hdmi_dai_ops` supplies startup, hw_params, trigger, and shutdown. Separate DAI driver templates describe OMAP4 and OMAP5 format capabilities.

## Control Flow
Platform probe requires `omap_hdmi_audio_pdata`, fills DMA parameters, selects OMAP4 or OMAP5 DAI capabilities by version, registers the component on the DSS device, registers sDMA, allocates a simple card with dummy codec, and registers it. Startup applies 128-byte period/buffer alignment constraints, stores current stream, and calls `audio_startup()` with an abort callback. `hw_params` chooses DMA burst by sample format, fills IEC and CEA structures, then calls `audio_config()`. Trigger starts/stops DSS audio. Shutdown calls `audio_shutdown()` and clears current stream.

## Dependencies
The file depends on platform data from HDMI display code, ASoC, DMAengine PCM, sDMA registration from `sdma-pcm.h`, IEC/CEA ALSA definitions, and the external `omap_hdmi_audio_ops` callback contract.

## Integration Points
The DAI and PCM platform are registered against `ad->dssdev`, while the ASoC card device is the HDMI audio platform device. The card uses a dummy codec and a CPU DAI named after the DSS device. The abort callback stops the active PCM stream with `SNDRV_PCM_STATE_DISCONNECTED`.

## Risks
No platform data is fatal. OMAP5 only advertises S16_LE while OMAP4 advertises S16_LE and S24_LE. CEA channel allocation is simplified to 2, 6, or other channel counts. Current stream tracking assumes only one playback stream.

## Test/Build Signals
Build requires HDMI audio platform definitions and sDMA helper availability. Runtime signals include errors for missing platform data, unsupported version/format/rate, failed constraints, and card registration failures. Playback should call the DSS callbacks in startup, config, trigger, and shutdown order.
