# Research: sources/linux/include/uapi/linux/vsockmon.h

## Purpose
Defines packet-monitor metadata for observing AF_VSOCK traffic.

## Important APIs/data structures
`struct af_vsockmon_hdr` records source/destination CIDs and ports, packet length, transport, operation, and socket type. Enums define monitor operations and transport identifiers.

## Control flow
A monitor receives captured vsock packets prefixed with this header, then decodes operation and transport fields to display or analyze traffic.

## Dependencies
Includes `linux/virtio_vsock.h` for operation/type definitions and shared vsock context.

## Integration points
Used by packet capture tooling and kernel monitor paths for vsock debugging, especially virtio-vsock traffic.

## Risks
Monitor headers must remain stable for tooling. Operation values need to track transport header semantics so captures remain meaningful.

## Test/build signals
Signals include successful capture of connect/data/shutdown/reset flows and user-space decoder compatibility with the header layout.
