# Research: sources/linux/sound/usb/media.c

## Purpose
`media.c` adds optional Media Controller integration to the USB audio driver. It creates media entities and interface links for ALSA PCM streams, ALSA control devices, and USB audio mixers so tuner-like media devices can coordinate ownership with DVB/V4L2 and ALSA users.

## Important APIs/Data Structures
- `snd_media_device_create()` allocates/registers a `struct media_device` for the USB device and initializes mixer entities.
- `snd_media_device_delete()` removes stream and mixer media resources and deletes the media device.
- `snd_media_stream_init()` creates a media entity, devnode interface, and mixer link for one ALSA PCM substream.
- `snd_media_stream_delete()` tears down a stream media control.
- `snd_media_start_pipeline()` and `snd_media_stop_pipeline()` call `enable_source`/`disable_source` under `graph_mutex`.
- `struct media_ctl` represents a PCM stream entity and interface link.
- `struct media_mixer_ctl` represents an ALSA mixer entity, pads, and control devnode link.

## Control Flow
When USB audio probing requests media-controller support, `snd_media_device_create()` reuses an existing `chip->media_dev` or allocates a new one with `media_device_usb_allocate()`. It then calls `snd_media_mixer_init()` to create a shared ALSA control devnode and one mixer entity per USB mixer interface. If the media devnode is not registered yet, it registers the media device.

For each PCM stream, `snd_media_stream_init()` allocates a stream media control, selects playback or capture entity/interface types, initializes one pad, registers the entity, creates an ALSA PCM interface devnode, links entity to interface, and links the mixer entity to the PCM entity using pad 1 for playback and pad 2 for capture. Stream start/stop use media source callbacks if present. Device delete walks all PCM streams, deletes their media controls, deletes mixer controls, and frees the media device.

## Dependencies
- Media Controller core: media device allocation, entities, pads, links, pipelines, devnodes, and graph mutex.
- USB audio structures from `usbaudio.h`, `card.h`, and `mixer.h`.
- ALSA PCM/control device numbers.
- The code is compiled only when the header selects real functions through `CONFIG_SND_USB_AUDIO_USE_MEDIA_CONTROLLER`.

## Integration Points
This file connects `struct snd_usb_audio`, `struct snd_usb_substream`, and `struct usb_mixer_interface` to the kernel media graph. It is called from USB audio probe/stream lifecycle paths, and it lets media drivers serialize access to shared hardware resources through `enable_source` and `disable_source` callbacks.

## Risks
- Partial allocation paths must remove interface links, devnodes, entities, and heap objects in the right order.
- Mixer pad numbering is hard-coded: sink pad 0, playback source pad 1, capture source pad 2.
- Device creation logs mixer initialization errors and may continue depending on registration state, so media support can be absent while ALSA still works.
- Deletion checks media devnode registration before unregistering/removing objects, which assumes callers follow the device lifecycle.

## Test/Build Signals
Build signals require `CONFIG_SND_USB_AUDIO_USE_MEDIA_CONTROLLER` plus media controller headers. Runtime signals include `/dev/media*` creation for supported USB audio quirks, visible ALSA control/PCM/mixer entities in the media graph, enabled links between mixer and streams, and successful stream start/stop when media source callbacks are active.
