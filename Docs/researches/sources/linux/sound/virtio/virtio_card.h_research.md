# Research: sources/linux/sound/virtio/virtio_card.h

## Purpose
This header defines the shared private state and cross-file interfaces for the VirtIO sound driver.

## Important APIs/Data Structures
`struct virtio_snd_queue` wraps a virtqueue with a spinlock. `struct virtio_kctl` stores an ALSA control and optional enum items. `struct virtio_snd` stores the virtio device, queue array, ALSA card, pending control messages, event messages, PCM list, jack array, substream array, channel maps, control info, and counts. Inline helpers return queue wrappers and choose TX/RX queue for PCM direction.

## Control Flow
The header has no executable flow, but it shapes runtime interactions: probe initializes `struct virtio_snd`; control messages use the control queue; events use the event queue; PCM uses TX/RX queues; parse/build functions populate ALSA devices.

## Dependencies
It includes Linux virtio, ALSA core, VirtIO sound UAPI, `virtio_ctl_msg.h`, and `virtio_pcm.h`. Several referenced PCM types/functions are defined in files outside this work item.

## Integration Points
All listed virtio implementation files include this header. It declares jack, channel-map, and control-element parse/build/event APIs used by `virtio_card.c`.

## Risks
The central structure is shared across interrupt, process, and PM contexts, so locking ownership must remain clear. The header exposes internal arrays and counts directly to all helper files. Changes to queue indexing must match VirtIO spec constants.

## Test/Build Signals
Compile-time signals include successful cross-object type resolution and inline helper use. Runtime signals include correct queue selection, parsed counts matching device config, and event/control paths accessing initialized arrays only.
