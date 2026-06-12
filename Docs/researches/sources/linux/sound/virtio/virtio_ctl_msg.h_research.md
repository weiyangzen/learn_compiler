# Research: sources/linux/sound/virtio/virtio_ctl_msg.h

## Purpose
This header declares the VirtIO sound control-message API used by probe-time parsers and ALSA control operations.

## Important APIs/Data Structures
It forward-declares `struct virtio_snd` and opaque `struct virtio_snd_msg`. It declares refcount helpers, request/response accessors, allocator, generic send function, sync/async inline wrappers, cancel/complete helpers, query-info helper, and the virtqueue notification callback.

## Control Flow
The header has no executable flow except inline wrappers: `virtsnd_ctl_msg_send_sync()` calls `virtsnd_ctl_msg_send()` with `nowait=false`, while `virtsnd_ctl_msg_send_async()` uses `nowait=true`.

## Dependencies
It includes Linux atomic and virtio headers. Callers also need VirtIO sound UAPI request/response structures for typed access to the allocated message buffers.

## Integration Points
`virtio_card.c` installs `virtsnd_ctl_notify_cb()` for the control virtqueue and cancels pending messages on teardown. Jack, channel-map, PCM, and mixer-control code use allocation/query/send APIs.

## Risks
The message object is opaque, so callers must use the provided request/response accessors and honor refcount lifetime rules described in comments. Synchronous send consumes the message unless callers take an extra reference.

## Test/Build Signals
Build checks include correct declarations across all virtio objects. Runtime signals are successful sync queries, async completion, safe cancellation, and no use-after-free when callers retain extra references.
