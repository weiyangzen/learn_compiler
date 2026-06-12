# Research: sources/linux/include/uapi/linux/virtio_input.h

## Purpose
Defines the virtio input device ABI used to expose keyboard, pointer, tablet, and other input events over virtio. It describes configuration queries and the event format shared between guest drivers and device implementations.

## Important APIs/data structures
`enum virtio_input_config_select` selects config fields such as IDs, name, serial, properties, event bits, and absolute axes. `struct virtio_input_absinfo`, `struct virtio_input_devids`, `struct virtio_input_config`, and `struct virtio_input_event` describe axis metadata, device IDs, selected config payloads, and individual input events.

## Control flow
The config flow selects an item and subselector, then reads the returned size and union payload. Event flow is virtqueue based: device sends `type`, `code`, and `value` triples to the driver, mirroring Linux input event semantics.

## Dependencies
It depends on `linux/types.h` for fixed-width integer types. Semantic values for event types and codes line up with the broader Linux input subsystem.

## Integration points
Used with `VIRTIO_ID_INPUT` from `virtio_ids.h` and consumed by virtio input drivers and emulated devices in virtual machine monitors.

## Risks
Config union layout and little-endian fields are ABI-sensitive. Incomplete event bitmaps or incorrect axis ranges can lead to user-visible input misclassification.

## Test/build signals
Header compile tests cover the UAPI surface. Runtime signals include guest input enumeration, key/mouse/tablet event delivery, absolute axis calibration, and device identity checks.
