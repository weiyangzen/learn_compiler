# Research: sources/linux/sound/soc/codecs/hdmi-codec.c

## Purpose
`hdmi-codec.c` implements the generic ASoC codec facade used by HDMI encoder drivers that expose audio through platform data callbacks. It provides I2S and/or S/PDIF DAIs, converts ALSA PCM settings into `struct hdmi_codec_params`, exposes HDMI ELD and IEC958 controls, manages hotplug jack reporting, and delegates hardware-specific startup, shutdown, format, mute, prepare, and parameter programming to the parent HDMI driver.

## Important APIs and Data Structures
- `struct hdmi_codec_priv` stores copied `struct hdmi_codec_pdata`, current ELD, parsed ELD, channel-map state, stream busy lock, jack state, IEC958 status, and optional procfs ELD entry.
- `hdmi_codec_channel_alloc[]`, `hdmi_codec_8ch_chmaps[]`, and `hdmi_codec_stereo_chmaps[]` map HDMI/CEA speaker allocation and CA IDs into ALSA channel maps.
- DAI ops are split into `hdmi_codec_i2s_dai_ops` and `hdmi_codec_spdif_dai_ops`; both share startup, shutdown, hw_params, prepare, mute, and pcm_new paths, while only I2S has `.set_fmt`.
- `hdmi_driver` is the ASoC component driver. `hdmi_codec_probe()` is the platform probe entry point and dynamically builds the DAI driver array from platform data.

## Control Flow
Probe validates platform data, required callbacks, and requested DAI count, initializes private state and default IEC958 status, then creates I2S and/or S/PDIF DAI descriptors. During DAI probe, DAPM routes connect the DAI stream names to `"TX"` and `"RX"`, per-DAI format storage is allocated, and an optional procfs `eld#N` entry is created. `pcm_new` installs channel-map controls and per-PCM IEC958/ELD controls.

Playback startup optionally calls `audio_startup`, fetches ELD through `get_eld`, parses it, applies ALSA ELD hardware constraints, and chooses stereo or 8-channel maps. `hw_params` and `prepare` both call `hdmi_codec_fill_codec_params()`, populate IEC958 status with ALSA helpers, store the PCM bit format in the DAI format object, and call the parent callback. Shutdown resets the channel map, invokes parent `audio_shutdown`, and clears the one-stream `busy` flag.

Hotplug integration happens through `hook_plugged_cb`: `plugged_cb()` refreshes or clears ELD and reports `SND_JACK_AVOUT` through a registered ASoC jack.

## Dependencies
The file depends on ASoC core APIs, ALSA PCM constraints, IEC958 helpers, HDMI audio infoframe helpers, DRM ELD parsing, and the public `<sound/hdmi-codec.h>` platform-data contract. It does not directly touch HDMI hardware; all device-specific work is behind `hcd.ops`.

## Integration Points
Parent HDMI bridge/display drivers instantiate the platform device named by `HDMI_CODEC_DRV_NAME` with `struct hdmi_codec_pdata`. Machine drivers bind to `"i2s-hifi"` or `"spdif-hifi"` DAIs and may use `of_xlate_dai_id` through the parent callback. User space sees PCM channel maps, IEC958 playback controls, and volatile ELD bytes.

## Risks
Only one simultaneous active stream is supported for enabled directions; multi-stream users will get `-EINVAL`. Channel allocation depends on ELD speaker allocation and the static CEA table, so unusual HDMI 2.x speaker layouts may not map. Parent callback correctness is critical because the codec copies platform data but owns no hardware fallback. `hdmi_codec_shutdown()` assumes `audio_shutdown` is present, matching probe validation.

## Test and Build Signals
Build coverage requires the ASoC HDMI codec object plus DRM ELD headers and the HDMI codec platform-data users. Useful runtime signals are successful component registration, visible `"ELD"` and IEC958 controls, correct jack hotplug reports, accepted channel counts constrained by ELD, and parent callback traces for startup/hw_params/prepare/mute/shutdown.
