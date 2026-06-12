# Research: sources/linux/sound/virtio/virtio_card.c

## Purpose
This file is the main VirtIO sound driver module. It validates a VirtIO sound device, creates virtqueues, builds ALSA devices from virtio configuration, handles the event queue, and manages probe/remove and suspend/resume.

## Important APIs/Data Structures
It defines module parameter `virtsnd_msg_timeout_ms`, the `virtio_driver`, feature table `VIRTIO_SND_F_CTLS`, and helper functions for event queue setup/dispatch. Runtime state is `struct virtio_snd` from `virtio_card.h`.

## Control Flow
`virtsnd_validate()` checks config access, VirtIO 1.x compliance, nonzero timeout, and PCM validity. `virtsnd_probe()` allocates state, initializes lists/locks, finds virtqueues, marks the device ready, builds ALSA devices, and enables events. Event callbacks drain reported events under the event queue lock, dispatch jack/PCM/control notifications, and recycle event buffers. Remove/freeze disable events, cancel control messages, delete virtqueues, reset the device, cancel PCM work, free PCM messages, and release event buffers.

## Dependencies
It depends on virtio core/config APIs, ALSA card APIs, UAPI virtio sound IDs, and helper modules for PCM, jack, channel maps, control messages, and mixer controls.

## Integration Points
`virtsnd_build_devs()` calls parse/build routines for jacks, PCM, channel maps, and optional controls. Event dispatch routes to `virtsnd_jack_event()`, `virtsnd_pcm_event()`, and `virtsnd_kctl_event()`.

## Risks
Event callbacks run in interrupt context and must not sleep. Freeze/restore rebuilds virtqueues but relies on already-built ALSA state. Error paths call `virtsnd_remove()` from probe before full initialization, so remove must tolerate partially initialized fields.

## Test/Build Signals
Build requires all `virtio_snd-y` objects. Runtime tests include virtio device probe, feature negotiation with and without controls, event delivery, suspend/resume, remove during active streams, and timeout parameter validation.
