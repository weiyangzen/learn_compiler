# Research: sources/linux/drivers/usb/gadget/function/u_audio.h

## Purpose
This header defines the shared interface between USB Audio Class gadget functions and the ALSA-backed audio utility implemented in `u_audio.c`. It describes static stream capabilities, feature-unit controls, endpoint ownership, and exported lifecycle/control helpers.

## Important APIs and Data Structures
`struct uac_fu_params` describes a USB Audio feature unit with mute and volume capabilities. `struct uac_params` contains playback and capture channel masks, sample-rate arrays, sample sizes, feature-unit parameters, request count, and feedback drift limit. `struct g_audio` embeds `struct usb_function`, stores gadget/endpoints, max packet sizes, optional feedback endpoint, optional USB-control notification callback, the private `snd_uac_chip`, and `uac_params`. `func_to_g_audio()` converts a `usb_function` pointer, and `num_channels()` counts set bits in a channel mask.

## Control Flow
Callers fill `struct g_audio` and `uac_params`, then call `g_audio_setup()` to create the ALSA card. When USB alternate settings activate endpoints, callers invoke `u_audio_start_capture()` or `u_audio_start_playback()`; disable paths call the matching stop helpers. USB control handlers use the sample-rate, mute, and volume getters/setters to synchronize host-visible controls with ALSA-visible controls.

## Dependencies
The header depends on `<linux/usb/composite.h>` and `uac_common.h` for `UAC_MAX_RATES`. It forward-references `struct snd_uac_chip`, which is private to the implementation.

## Integration Points
This is the common contract for `f_uac1.c`, `f_uac2.c`, and related UAC helpers. Endpoint pointers and max packet sizes must match descriptors selected by the function driver, while `notify()` lets ALSA mixer changes trigger UAC control notifications.

## Risks
Sample-rate arrays must be zero-terminated within `UAC_MAX_RATES`, and channel masks must accurately match descriptors. Missing endpoint pointers for enabled directions will fail at runtime. `fb_max` affects feedback pitch bounds and bandwidth assumptions.

## Test and Build Signals
Compile users should see consistent prototypes with `u_audio.c`. Runtime validation includes ALSA controls reflecting configured feature units, correct channel counts from masks, and successful stream start/stop for every advertised playback or capture direction.
