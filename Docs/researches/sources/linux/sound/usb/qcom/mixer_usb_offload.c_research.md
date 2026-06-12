# Research: sources/linux/sound/usb/qcom/mixer_usb_offload.c

## Purpose
This file creates read-only ALSA controls that expose Qualcomm USB audio offload routing information for each playback PCM. User space can query whether a USB playback PCM is mapped to an offload card route and PCM route managed by the SoC USB backend.

## Important APIs/Data Structures
The exported entry point is `snd_usb_offload_create_ctl(struct snd_usb_audio *chip, struct device *bedev)`. It creates two `struct snd_kcontrol_new` templates per eligible playback PCM: `snd_usb_offload_mapped_card_ctl` and `snd_usb_offload_mapped_pcm_ctl`.

`PCM_IDX()` and `CARD_IDX()` decode `kcontrol->private_value`, which stores the USB sound card number in the upper 16 bits and the PCM index in the lower 16 bits. The get callbacks call `snd_soc_usb_update_offload_route()` with either `SND_SOC_USB_KCTL_CARD_ROUTE` or `SND_SOC_USB_KCTL_PCM_ROUTE`.

## Control Flow
`snd_usb_offload_create_ctl()` walks `chip->pcm_list`, selects playback substreams with an endpoint number, skips PCM indexes above `0xff`, and adds two read-only card-interface controls for each remaining PCM. Each control name includes the PCM index and each control's private value records the card/PCM pair.

When a control is read, the callback asks the SoC USB backend to update the route values for the stored card/PCM playback route. On backend failure it returns `-1` values in the integer array but returns success to ALSA so the control read itself completes.

## Dependencies
The file depends on ALSA control/core APIs, local USB audio structures from `../usbaudio.h` and `../card.h`, mixer helpers, and the ASoC USB backend API from `<sound/soc-usb.h>`. It is declared by `mixer_usb_offload.h`.

## Integration Points
`qc_audio_offload.c` calls `snd_usb_offload_create_ctl()` during USB audio offload probe after it determines available playback PCMs and before it calls `snd_soc_usb_connect()`. The controls bridge regular ALSA mixer inspection to SoC USB offload route state.

## Risks
The code mutates static `snd_kcontrol_new` templates while adding controls, so concurrent creation would be risky if multiple devices were processed simultaneously without higher-level serialization. The local `ctl_name` buffer is copied by `snd_ctl_new1()` in normal ALSA behavior; if that assumption changed, names would dangle. The `.info` callbacks set `uinfo->count = 1`, while get callbacks may write two integer slots on failure, which is worth auditing.

## Test/Build Signals
Build validation requires `CONFIG_SND_USB_AUDIO_QMI` and the SoC USB symbols used by `snd_soc_usb_update_offload_route()`. Runtime validation is the appearance of "USB Offload Playback Card Route PCM#N" and "USB Offload Playback PCM Route PCM#N" controls for playback-capable USB PCMs and sane route values when the backend is present.
