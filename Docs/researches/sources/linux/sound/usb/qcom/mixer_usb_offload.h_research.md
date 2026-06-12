# Research: sources/linux/sound/usb/qcom/mixer_usb_offload.h

## Purpose
This header declares the Qualcomm USB offload mixer-control creation helper.

## Important APIs/Data Structures
The only API is `snd_usb_offload_create_ctl(struct snd_usb_audio *chip, struct device *bedev)`. It takes the USB audio chip whose PCMs should receive read-only route controls and the backend device used as the control chip data.

## Control Flow
The header contains no runtime logic. It defines the link between `qc_audio_offload.c` and `mixer_usb_offload.c`.

## Dependencies
The prototype references `struct snd_usb_audio` and `struct device`; including code must have suitable declarations from the USB audio and Linux device headers.

## Integration Points
The Qualcomm offload probe path calls this helper after discovering eligible playback PCMs. The helper adds ALSA controls that query SoC USB route state.

## Risks
The header is small; the main risk is that callers must only invoke the helper when the SoC USB backend device is valid and the USB audio PCM list has been populated.

## Test/Build Signals
Build validation is successful linkage between `qc_audio_offload.o` and `mixer_usb_offload.o`. Runtime validation is indirect through the creation and readability of offload route controls.
