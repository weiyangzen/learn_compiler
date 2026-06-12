# Research: sources/linux/net/ceph/auth_x_protocol.h

## Purpose
Defines CephX wire constants and packed protocol structures shared by the CephX implementation.

## Important APIs and Data Structures
Constants include ticket request op bits, key-usage values for ticket/session/authorizer encryption, and `CEPHX_ENC_MAGIC`. Packed structs describe ticket blobs, request/reply headers, monitor challenge, authenticate request, service ticket request, challenge blob, service authorizer parts, challenge/reply payloads, and encrypted headers.

## Control Flow
The header has no executable flow. `auth_x.c` serializes and deserializes these structures in the monitor and service authentication state machines.

## Dependencies
Uses fixed-width kernel integer types and little-endian fields. It is guarded by `__FS_CEPH_AUTH_X_PROTOCOL`.

## Integration Points
`auth_x.c` includes this header to build monitor requests, parse ticket replies, encrypt authorizers, decrypt challenges/replies, and validate encrypted magic.

## Risks
These packed layouts are protocol contracts with Ceph monitors and OSD/MDS services. Field order, struct version, endian annotation, or key-usage value changes must match cluster-side protocol changes. Incorrect packing would break on-wire compatibility.

## Test/Build Signals
Build validation is through CephX compilation. Runtime signals include successful auth against monitors implementing CephX, service authorizer challenges, and compatibility with older and Nautilus-plus ticket reply formats.
