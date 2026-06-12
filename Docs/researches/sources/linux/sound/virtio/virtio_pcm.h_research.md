# Research: sources/linux/sound/virtio/virtio_pcm.h

## Purpose
This header defines the shared PCM state and function contracts used by the virtio-snd PCM parser, ALSA ops layer, and virtqueue message layer.

## Important APIs/Data Structures
`struct virtio_pcm_substream` is the central per-stream object: it links back to `virtio_snd`, stores node/stream IDs, ALSA `substream`, indirect PCM state, hardware constraints, period work, locking, buffer position, transfer flags, message arrays, pending-message count, and a wait queue for queue drain. `struct virtio_pcm_stream` groups playback or capture substreams plus channel maps. `struct virtio_pcm` represents one ALSA PCM device keyed by VirtIO function node ID. The header exports `virtsnd_pcm_ops` and all parse/build/event/message helpers.

## Control Flow
The header itself has no execution path, but its object graph defines control flow: device parse allocates `virtio_pcm_substream`, build attaches ALSA `snd_pcm_substream`, ops change state and allocate messages, and interrupt callbacks update `hw_ptr` and wake ALSA.

## Dependencies
It depends on Linux atomics and VirtIO config types, plus ALSA PCM and `snd_pcm_indirect` helpers. It forward-declares VirtIO PCM/message structures to avoid circular inclusion with `virtio_card.h`.

## Integration Points
Every file in this virtio PCM group shares these declarations. `virtio_card` provides the parent `virtio_snd`; control, jack, channel-map, and queue code interact through the exported functions and fields.

## Risks
Several fields are shared between interrupt and process contexts, so callers must honor the documented lock expectations. Message lifetime is split across ops, queue completion, and device release; misuse can lead to backend access after free.

## Test/Build Signals
Compilation validates signature consistency across the virtio-snd objects. Runtime validation comes from ALSA open/prepare/trigger/close cycles and queue drain behavior using the `msg_empty` wait queue.
