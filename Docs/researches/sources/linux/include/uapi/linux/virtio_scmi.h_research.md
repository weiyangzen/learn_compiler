# Research: sources/linux/include/uapi/linux/virtio_scmi.h

## Purpose
Defines feature and virtqueue constants for transporting Arm SCMI messages over virtio.

## Important APIs/data structures
Exports `VIRTIO_SCMI_F_P2A_CHANNELS`, `VIRTIO_SCMI_F_SHARED_MEMORY`, and queue indexes `VIRTIO_SCMI_VQ_TX`, `VIRTIO_SCMI_VQ_RX`, plus maximum queue count.

## Control flow
A driver negotiates optional platform-to-agent event channels or shared memory, sends SCMI commands on the TX queue, and receives asynchronous events on the RX queue when supported.

## Dependencies
It includes `linux/virtio_types.h`, though this file only defines constants.

## Integration points
Used by SCMI transport drivers, firmware protocol layers, and VMM or firmware endpoints exposing SCMI services through virtio.

## Risks
Queue index mismatches can route commands/events incorrectly. Shared-memory negotiation must be consistent with the SCMI transport implementation.

## Test/build signals
Signals include SCMI protocol enumeration over virtio, command/response tests, event delivery tests, and feature-negotiation coverage for shared memory.
