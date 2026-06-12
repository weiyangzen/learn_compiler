# Research: sources/linux/include/sound/hdmi-codec.h

## Purpose
This header defines the ASoC HDMI codec platform API between CPU DAIs and HDMI encoder/display drivers. It packages DAI format, HDMI audio parameters, plug callbacks, encoder operations, and codec initialization data.

## Important APIs/Data Structures
`struct hdmi_codec_daifmt` describes audio bus format, clock polarity/provider roles, and PCM or IEC958 bit format. `struct hdmi_codec_params` carries CEA infoframe, IEC958 channel status, sample rate, width, and channels. `struct hdmi_codec_ops` supplies startup, hw_params or prepare, shutdown, mute, ELD, DAI-id lookup, and plug-callback hooks. `struct hdmi_codec_pdata` advertises I2S/SPDIF capabilities, capture/playback disable flags, max channels, and private encoder data. `HDMI_CODEC_DRV_NAME` names the codec driver.

## Control Flow
An HDMI encoder registers an `hdmi-codec` platform device with `hdmi_codec_pdata`. ASoC stream startup calls encoder startup, configures audio through `hw_params` or `prepare`, optionally mutes/unmutes the stream, and calls shutdown on close. Hotplug handling may be wired through `hook_plugged_cb`; ELD is fetched through `get_eld`.

## Dependencies
The header includes OF graph, HDMI infoframe, ALSA AES/IEC958 definitions, ASoC, and UAPI ALSA types. It forward-declares ASoC component/jack types used by callback signatures.

## Integration Points
It integrates DRM/display bridge drivers, SoC CPU DAIs, and the generic ASoC HDMI codec driver. The private `data` pointer lets an encoder bind callbacks back to its own device state.

## Risks
Either `hw_params` or `prepare` must be supplied; missing both breaks stream setup. Clock-provider and inversion flags must match the physical bus. ELD and plug callbacks cross display/audio lifetimes, so stale device pointers or missing hotplug teardown can cause incorrect jack state.

## Test/Build Signals
Build signals are ASoC HDMI codec and platform encoder compilation. Runtime signals include HDMI PCM/SPDIF playback, valid infoframes/channel status, ELD availability, plug notification, and clean shutdown/mute behavior.
