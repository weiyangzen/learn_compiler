# Research: sources/linux/sound/virtio/virtio_jack.c

## Purpose
This file implements VirtIO sound jack discovery, ALSA jack creation, and jack connection event handling. It supports plug/unplug notifications, while jack remapping is explicitly unsupported.

## Important APIs/Data Structures
`struct virtio_jack` stores the ALSA jack pointer, HDA node ID, feature bits, pin default configuration, pin caps, connection state, and ALSA jack type. Public APIs are `virtsnd_jack_parse_cfg()`, `virtsnd_jack_build_devs()`, and `virtsnd_jack_event()`.

## Control Flow
Parsing reads the jack count from virtio config, allocates `snd->jacks`, queries `VIRTIO_SND_R_JACK_INFO`, and copies per-jack HDA-style metadata. Building derives a label and `SND_JACK_*` type from the HDA default configuration, creates each ALSA jack, stores private data, and reports the initial connected state. Event handling validates the jack ID, updates `connected` based on the event code, and reports the new state to ALSA.

## Dependencies
It depends on virtio config/control query APIs, ALSA jack APIs, HDA pin default macros, and VirtIO sound UAPI jack structures/events.

## Integration Points
`virtio_card.c` calls parse before device build and dispatches jack connected/disconnected events from the event virtqueue. ALSA users observe jack state through standard jack controls/input events.

## Risks
Labels and types are inferred from HDA default configuration; unusual device values fall back to generic labels/types. Events are ignored when IDs are out of range. Remap requests are not implemented.

## Test/Build Signals
Runtime tests should cover zero jacks, headphone/mic/HDMI labels, initial connected state reporting, plug/unplug event delivery, invalid event IDs, and suspend/resume with event queue restoration.
