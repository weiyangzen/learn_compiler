# Research: sources/linux/include/uapi/linux/virtio_scsi.h

## Purpose
Defines the virtio SCSI ABI for command submission, task management, asynchronous notifications, events, feature bits, and device configuration.

## Important APIs/data structures
Key structs include command request/response variants, task management request/response, asynchronous notification request/response, event records, and `struct virtio_scsi_config`. Constants define CDB/sense sizes, feature bits, response status values, task management functions, event types, and task attributes.

## Control flow
The driver submits SCSI CDB requests on request queues, receives response/sense/status data, sends control queue task-management or async notification commands, and consumes event queue notifications for resets, hotplug, and parameter changes.

## Dependencies
It includes `linux/virtio_types.h` for virtio-endian fields.

## Integration points
Integrates with the Linux SCSI midlayer, virtio transports, storage backends in hypervisors, and hotplug/change notification paths.

## Risks
CDB and sense buffer sizing is ABI-visible. Incorrect LUN encoding, response status mapping, or event handling can break storage error recovery and hotplug.

## Test/build signals
Runtime signals include disk discovery, SCSI inquiry/read/write, reset/task-management tests, hotplug events, T10 PI feature coverage, and queue depth validation.
