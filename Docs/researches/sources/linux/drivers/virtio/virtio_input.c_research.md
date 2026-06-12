# Research: sources/linux/drivers/virtio/virtio_input.c

## Purpose

`virtio_input.c` implements the virtio input driver for virtual keyboards, mice, tablets, and similar devices. It maps virtio input configuration into a Linux `input_dev`, receives input events from the host, and sends status events such as LED or sound updates back to the device.

## Important APIs/Data Structures

- `struct virtio_input` stores the virtio device, Linux input device, identity strings, event/status virtqueues, a fixed array of input event buffers, a lock, and a readiness flag.
- `virtinput_init_vqs()` creates the `events` and `status` virtqueues.
- `virtinput_cfg_select()`, `virtinput_cfg_bits()`, and `virtinput_cfg_abs()` read virtio input configuration space.
- `virtinput_recv_events()` drains host-provided events and reports them via `input_event()`.
- `virtinput_send_status()` allocates and queues status events to the host.
- Driver lifecycle is handled by `virtinput_probe()`, `virtinput_remove()`, and PM freeze/restore hooks.

## Control Flow

Probe requires `VIRTIO_F_VERSION_1`, allocates state, creates virtqueues, allocates an input device, reads name/serial/device IDs and capability bitmaps from config space, configures absolute axes and multitouch slots if present, marks the virtio device ready, sets `ready`, registers the input device, and fills the event queue with reusable buffers.

Incoming event callbacks hold the device lock while checking readiness and draining buffers, temporarily drop the lock while calling into the input subsystem, then requeue each event buffer and kick the queue. Status events from the input subsystem allocate a status buffer, skip multitouch MSC_TIMESTAMP forwarding, queue the buffer while ready, and free completed status buffers in the status callback. Removal and freeze clear readiness, unregister/reset/delete queues, detach unused status buffers, and free state or prepare for restore.

## Dependencies

The driver depends on virtio core/config/virtqueue APIs, Linux input and multitouch APIs, DMA cache-clean virtqueue helpers for event buffers, endian conversion helpers, and optional PM sleep support.

## Integration Points

- Registers as a virtio driver for `VIRTIO_ID_INPUT`.
- Exposes host-defined input capabilities to the Linux input subsystem.
- Sends kernel-to-device status updates through the status virtqueue.
- Uses virtio core readiness and reset/delete-queue lifecycle.

## Risks

- Readiness and queue access are IRQ-sensitive and protected by `vi->lock`; races during remove/freeze could otherwise queue after reset.
- Status buffers are dynamically allocated with `GFP_ATOMIC` and must be freed on completion or enqueue failure.
- Event queue depth is capped by the fixed `evts[64]` array even if the virtqueue is larger.
- Multitouch timestamp feedback is explicitly suppressed to avoid event amplification loops.
- Probe sets the device ready before input registration; error handling must clear readiness before freeing.

## Test/Build Signals

Build signals include `CONFIG_VIRTIO_INPUT`, `CONFIG_VIRTIO`, and `CONFIG_INPUT`. Runtime signals include successful binding to modern virtio input devices, input device registration with correct capabilities, event delivery through evdev, LED/sound status updates, clean removal with no leaked status buffers, and PM freeze/restore preserving event delivery after queues are recreated.
