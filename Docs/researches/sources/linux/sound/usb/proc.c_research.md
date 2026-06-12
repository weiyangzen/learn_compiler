# Research: sources/linux/sound/usb/proc.c

## Purpose
This file creates read-only ALSA proc entries for USB audio devices and streams. It reports the USB bus/device address, USB vendor/product ID, supported PCM formats, channel maps, endpoint/sync endpoint details, and live stream status.

## Important APIs/Data Structures
The exported functions are `snd_usb_audio_create_proc(struct snd_usb_audio *chip)` and `snd_usb_proc_pcm_format_add(struct snd_usb_stream *stream)`. Proc readers use `struct snd_info_entry` and `struct snd_info_buffer`. Stream reporting walks `struct snd_usb_substream`, `struct audioformat`, `struct snd_usb_endpoint`, and channel-map data from `struct snd_pcm_chmap_elem`.

The static `channel_labels[]` table maps ALSA channel map constants to short labels. `get_full_speed_hz()` and `get_high_speed_hz()` convert USB feedback frequency units into Hz for status display.

## Control Flow
`snd_usb_audio_create_proc()` registers `usbbus` and `usbid` entries on the sound card. Their readers check `chip->shutdown` and print either bus/device numbers or the packed USB ID components.

`snd_usb_proc_pcm_format_add()` creates `streamN` proc entries for each PCM stream. A stream read prints the card and PCM name, then optionally emits playback and capture sections. Each section prints running/stopped status, current interface/altset and endpoint status under `chip->mutex`, then lists every available audio format with rates, formats, channels, endpoint direction/sync type, data interval, bit depth, DSD flags, channel map, sync endpoint, and implicit feedback status.

## Dependencies
This file depends on ALSA core/info/PCM APIs, Linux USB descriptors, and local USB audio definitions from `usbaudio.h`, `helper.h`, `card.h`, `endpoint.h`, and `proc.h`. It reads endpoint runtime fields such as `curpacksize`, `freqm`, `freqshift`, and `syncmaxsize`.

## Integration Points
Card setup calls `snd_usb_audio_create_proc()` to add device-level proc entries. Stream construction calls `snd_usb_proc_pcm_format_add()` so users can inspect each PCM's capabilities under ALSA procfs. The displayed status reflects endpoint state managed by `pcm.c` and `endpoint.c`.

## Risks
Proc output is diagnostic and read-only, but it observes live stream structures. The status path uses `chip->mutex`, while the format-list path assumes the list is stable for the lifetime of the stream entry. Channel labels are bounded with an array-size check, printing `--` for unknown labels. Frequency conversion is approximate and display-only.

## Test/Build Signals
Build validation requires ALSA proc APIs and USB audio structs to match. Runtime validation is the presence of `usbbus`, `usbid`, and `streamN` entries for USB audio cards, with sane format/rate/endpoint output before streaming and live packet/frequency/status output while playback or capture is running.
