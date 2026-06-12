# Research: sources/linux/include/sound/omap-hdmi-audio.h

## Purpose
This header defines the OMAP DSS HDMI audio platform interface. It lets an HDMI audio driver pass IEC958/CEA audio metadata and control audio startup, configuration, start/stop, and shutdown through display-subsystem callbacks.

## Important APIs/Data Structures
`struct omap_dss_audio` holds pointers to IEC958 channel status and CEA-861 audio infoframe data. `struct omap_hdmi_audio_ops` provides startup, shutdown, start, stop, and config callbacks. `struct omap_hdmi_audio_pdata` carries the device pointer, hardware version, audio DMA address, and ops table.

## Control Flow
The platform data binds an HDMI audio component to a DSS HDMI device. Stream setup calls startup, configures audio metadata and DMA-related state through `audio_config`, starts output, and later stops/shuts down the path. Startup can receive an abort callback for display-side cancellation.

## Dependencies
The header includes OMAP DSS platform data. It relies on ALSA IEC958 and CEA audio structures being visible through the display/audio includer context.

## Integration Points
It connects OMAP display subsystem HDMI support with ALSA/ASoC HDMI audio handling. The `audio_dma_addr` field is the handoff point for audio DMA programming.

## Risks
The platform-data pointer model requires strict lifetime ownership. Audio infoframe and channel-status pointers must remain valid during configuration. DMA address and hardware version mismatches can prevent audio output or corrupt transfers.

## Test/Build Signals
Build signals are OMAP HDMI audio users compiling. Runtime signals include HDMI audio startup/config/start/stop sequencing, correct IEC958/CEA metadata, valid DMA address use, and clean abort/shutdown handling.
