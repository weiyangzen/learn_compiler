# Research: sources/linux/include/uapi/linux/virtio_vsock.h

## Purpose
Defines the virtio transport header for AF_VSOCK communication between guest and host or guest peers.

## Important APIs/data structures
Exports `VIRTIO_VSOCK_F_SEQPACKET`, `struct virtio_vsock_config`, event IDs, `struct virtio_vsock_event`, `struct virtio_vsock_hdr`, socket type enum, operation enum, shutdown enum, and read/write flags.

## Control flow
A driver discovers the guest CID, sends packets with source/destination CID and port, length, type, operation, flags, buffer allocation, and forwarding count, and processes events such as transport reset.

## Dependencies
Includes `linux/types.h`, `linux/virtio_ids.h`, and `linux/virtio_config.h`.

## Integration points
Works with `vm_sockets.h`, virtio vsock drivers, host services, container/VM agents, and monitoring via `vsockmon.h`.

## Risks
Header length, buffer allocation, and credit/forward-count handling affect flow control. Incorrect op/type mapping breaks stream shutdown and seqpacket behavior.

## Test/build signals
Signals include guest-host connect, stream and seqpacket transfer, shutdown semantics, credit exhaustion/recovery, reset event handling, and CID discovery.
