# Research: sources/linux/sound/usb/caiaq/audio.c

## Purpose
Implements PCM audio streaming for Native Instruments caiaq devices over paired isochronous capture/playback endpoints.

## Important APIs/data structures
Exports `snd_usb_caiaq_audio_init`, `snd_usb_caiaq_audio_disconnect`, and `snd_usb_caiaq_audio_free`. Uses `N_URBS`, `FRAMES_PER_URB`, endpoint constants, `snd_pcm_hardware`, `snd_usb_caiaq_cb_info`, PCM ops, per-stream substream arrays, and URB arrays.

## Control flow
Audio init computes stream counts from device spec, creates the ALSA PCM, configures supported rates by USB ID, allocates callback info and URBs. Prepare sets data alignment offsets, locks the active rate for all streams, sends audio params over EP1, starts capture URBs, and waits for output to run. Capture URB completion finds a free output URB, reads input samples, fills output samples/check bytes with matching packet layout, signals periods, submits output, then requeues input.

## Dependencies
Depends on ALSA PCM, USB isochronous APIs, `device.h` command helpers, and CAIAQ device spec.

## Integration points
`device.c` calls init/free/disconnect based on reported audio channels. EP1 command path sets sample rate/depth/bpp. ALSA clients interact through PCM ops.

## Risks
Streaming is full-duplex and output packet sizes mirror input actual lengths. Alignment modes 0/2/3 have distinct check-byte rules. Panic flags force XRUN. URB allocation cleanup must handle partial allocation.

## Test/build signals
Signals include PCM device creation, supported rate constraints per product, successful audio parameter acknowledgement, no input/output panic warnings, and clean URB kill/free on disconnect.
