# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/bcm2835-ctl.c

## Purpose
`bcm2835-ctl.c` implements ALSA mixer and IEC958/SPDIF controls for the BCM2835 audio driver. It stores volume, mute, route, and SPDIF status in `struct bcm2835_chip` and forwards changed controls to firmware-backed streams.

## Important APIs/Data Structures
Public entry points are `snd_bcm2835_new_headphones_ctl()` and `snd_bcm2835_new_hdmi_ctl()`. Internal control handlers include `snd_bcm2835_ctl_info()`, `snd_bcm2835_ctl_get()`, `snd_bcm2835_ctl_put()`, SPDIF default/mask handlers, and `create_ctls()`. Control templates are `snd_bcm2835_ctl[]` and `snd_bcm2835_spdif[]`.

## Control Flow
Control creation sets the mixer name and registers ALSA controls on the card. Get/info callbacks report current cached values and limits. Put callbacks validate input, update the chip under `audio_mutex`, and call `bcm2835_audio_set_chip_ctls()` so each open stream sends updated firmware control messages. HDMI additionally registers IEC958 default and mask controls.

## Dependencies
The file depends on ALSA core, control, TLV, and IEC958 definitions, plus `bcm2835.h` for chip state, control enum values, routes, and VCHIQ control-send prototypes.

## Integration Points
`bcm2835.c` calls `snd_bcm2835_new_headphones_ctl()` or `snd_bcm2835_new_hdmi_ctl()` while constructing child ALSA cards. `bcm2835-vchiq.c` implements `bcm2835_audio_set_ctls()`, which sends the cached control state to VideoCore firmware.

## Risks
The mute naming is counterintuitive: `chip->mute` is compared so that false sends `CHIP_MIN_VOLUME`, while true sends converted volume. Control changes are cached even if firmware update fails, and the error is logged but not returned from `snd_bcm2835_ctl_put()`. Route control support exists in the generic handlers but no route control is present in the listed `snd_bcm2835_ctl[]`.

## Test/Build Signals
Build signals include successful ALSA control symbol resolution. Runtime signals include visible `PCM Playback Volume`, `PCM Playback Switch`, and HDMI IEC958 controls in ALSA, correct value bounds, and firmware control messages updating all open substreams without errors.
