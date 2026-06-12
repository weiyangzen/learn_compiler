# Research: sources/linux/sound/usb/pcm.c

## Purpose
This file implements the ALSA PCM operations for the USB audio driver. It selects compatible USB audio formats, opens and configures data/sync endpoints, enforces hardware constraints, handles runtime power and UAC3 power domains, prepares and retires isochronous URBs, updates PCM pointers, and registers playback/capture operation tables.

## Important APIs/Data Structures
Exported helpers include `snd_usb_set_pcm_ops()`, `snd_usb_pcm_suspend()`, `snd_usb_pcm_resume()`, `snd_usb_pcm_has_fixed_rate()`, `snd_usb_init_pitch()`, `snd_usb_preallocate_buffer()`, `snd_usb_audioformat_set_sync_ep()`, `snd_usb_find_format()`, `snd_usb_find_substream_format()`, `snd_usb_hw_params()`, and `snd_usb_hw_free()`.

The central objects are `struct snd_usb_substream`, `struct snd_usb_stream`, `struct audioformat`, `struct snd_usb_endpoint`, `struct snd_pcm_runtime`, and ALSA `struct snd_pcm_hw_params`. The file defines endpoint-start flags `SUBSTREAM_FLAG_DATA_EP_STARTED` and `SUBSTREAM_FLAG_SYNC_EP_STARTED`, a generic `snd_usb_hardware` capability template, and playback/capture `struct snd_pcm_ops`.

## Control Flow
PCM open uses `snd_usb_pcm_open()` to reject already-opened substreams, initialize ALSA runtime hardware, install USB-specific constraints through `setup_hw_info()`, autoresume the device, and initialize media stream state. `snd_usb_pcm_close()` stops media state, moves a stream power domain toward D1, autosuspends, and clears `opened`.

`snd_usb_hw_params()` starts the media pipeline, finds a matching `audioformat`, resolves implicit feedback sync formats when needed, locks shutdown state, moves the UAC3 power domain to D0, opens compatible data/sync endpoints, links sync to data, stores `cur_audiofmt`, and programs endpoint parameters. `snd_usb_hw_free()` reverses that by stopping endpoints, syncing pending stops, closing endpoints, clearing `cur_audiofmt`, and stopping the media pipeline.

`snd_usb_pcm_prepare()` prepares endpoints, applies format quirks when the endpoint setup changes, resets software counters, and starts endpoints early for non-low-latency playback. Trigger callbacks then attach endpoint callbacks and start/stop endpoints according to ALSA trigger commands. Playback URB preparation copies or transforms PCM/DSD data into URBs, while capture retirement copies received packets into the ring buffer and emits period notifications.

## Dependencies
The file depends on USB core APIs, ALSA PCM/core APIs, and local USB audio modules: `card.h`, `quirks.h`, `endpoint.h`, `helper.h`, `clock.h`, `power.h`, `media.h`, and `implicit.h`. It calls endpoint operations such as `snd_usb_endpoint_open()`, `snd_usb_endpoint_start()`, `snd_usb_endpoint_prepare()`, and `snd_usb_endpoint_set_params()`, power helpers from `power.c`, media helpers, and implicit feedback format helpers.

## Integration Points
Stream creation code calls `snd_usb_set_pcm_ops()` to attach these callbacks to each ALSA PCM. Format parsing code provides `audioformat` entries consumed by this file. The Qualcomm offload code in this group also calls `snd_usb_hw_params()` and `snd_usb_hw_free()` directly to enable and disable offloaded streams without going through normal user-space PCM triggers.

## Risks
Endpoint state is shared between ALSA trigger paths, hardware parameter changes, suspend/resume, implicit feedback peers, and offload users, so lock ordering around `chip->mutex`, shutdown locks, and endpoint flags is critical. Hardware constraints must account for endpoints already in use; otherwise duplex or implicit feedback streams can select incompatible rates/formats. URB pointer accounting has wraparound, DSD marker insertion, transfer-length quirks, and low-latency behavior that can cause underruns, bad delay reporting, or memory corruption if miscomputed.

## Test/Build Signals
Build signals include successful compilation of the USB audio driver and any external users of the exported symbols. Runtime signals include opening playback and capture PCMs, changing rates/formats/channels, suspend/resume, implicit feedback devices, DSD DoP/bit-reversal devices, and observing stable pointer/period behavior without XRUNs. Useful test points are `aplay`/`arecord`, ALSA hw_params negotiation, USB disconnect during streaming, and offload enable/disable paths that call the exported hw helpers.
