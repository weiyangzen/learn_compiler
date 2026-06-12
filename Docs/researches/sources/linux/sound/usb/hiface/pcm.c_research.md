# Research: sources/linux/sound/usb/hiface/pcm.c

## Purpose
`pcm.c` implements playback-only ALSA PCM support for hiFace compatible USB-SPDIF devices. It manages vendor sample-rate commands, fixed bulk URBs, ring-buffer copying, and PCM callbacks.

## Important APIs/data structures
Public functions are `hiface_pcm_init()` and `hiface_pcm_abort()`. Internal structures are `pcm_urb`, `pcm_substream`, and `pcm_runtime`. Hardware constants define output endpoint `0x2`, eight URBs, 4096-byte packets, and supported S32_LE stereo rates.

## Control flow
Open installs PCM hardware constraints and optional extra 352.8/384 kHz rates. Prepare stops any old stream, resets offsets, sends the vendor rate command, submits zero-filled URBs, and waits for the first completion to mark running. The URB completion handler wakes startup, copies or silences one packet, notifies period elapsed, and resubmits. Trigger only toggles active playback. Close stops the stream and deactivates the substream.

## Dependencies
It depends on ALSA PCM APIs, USB bulk URBs, `chip.h`, and vendor-specific USB control message values.

## Integration points
`chip.c` calls `hiface_pcm_init()` during probe and `hiface_pcm_abort()` on disconnect. ALSA users interact through the created "USB-SPDIF Audio" playback PCM.

## Risks
The driver uses fixed 4096-byte packet movement and word-swaps 32-bit samples, so format or period assumptions must hold. Panic state permanently blocks PCM after URB failure until restart. `hiface_pcm_init_urb()` must free already allocated buffers on partial failure.

## Test/build signals
Signals include supported rate constraints, successful vendor rate control, stream startup wake within one second, period callbacks, and no bulk URB endpoint type errors.
