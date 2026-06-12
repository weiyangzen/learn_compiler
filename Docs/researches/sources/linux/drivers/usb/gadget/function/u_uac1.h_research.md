# Research: sources/linux/drivers/usb/gadget/function/u_uac1.h

## Purpose
This header defines defaults and configfs option state for the modern USB Audio Class 1 gadget function.

## Important APIs and Data Structures
Default macros define endpoint packet size, playback/capture channel masks, sample rates, sample sizes, request counts, interrupt request count, and default mute/volume capabilities/ranges. `struct f_uac1_opts` embeds a USB function instance and stores capture/playback channel masks, rate arrays, sample sizes, feature-unit mute/volume fields, request count, bound flag, user-visible descriptor string names, mutex, and refcount.

## Control Flow
The UAC1 function allocates this option state, configfs fills or defaults stream parameters and names, bind maps these options into USB Audio descriptors and a `struct g_audio`/`struct uac_params`, and active streaming uses the shared `u_audio.c` runtime.

## Dependencies
The header depends on USB composite declarations and `uac_common.h` for `UAC_MAX_RATES`.

## Integration Points
`f_uac1.c` consumes these options to configure Audio Class 1 descriptors and ALSA controls through `u_audio.h`. String fields allow configfs users to customize function, terminal, channel, and feature-unit labels.

## Risks
Rate arrays must remain valid zero-terminated lists. Volume min/max/resolution must be coherent, or ALSA and USB controls may disagree. Bound/refcount locking must prevent descriptor-affecting mutations while active.

## Test and Build Signals
Build signal is UAC1 function compilation. Runtime checks include configfs attribute defaults, host UAC1 enumeration, ALSA card creation through `u_audio.c`, playback/capture streaming at configured rates, and mute/volume control synchronization.
