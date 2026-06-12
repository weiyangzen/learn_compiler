# Research: sources/linux/include/uapi/linux/virtio_rng.h

## Purpose
Provides the minimal UAPI hook for virtio random number generator devices. The header identifies the device through standard virtio includes and carries no device-specific structs because entropy is transferred as raw virtqueue data.

## Important APIs/data structures
There are no local structs or feature macros. The important API is inclusion of `virtio_ids.h` and `virtio_config.h`, which lets consumers bind to `VIRTIO_ID_RNG` and use common virtio config semantics.

## Control flow
Runtime flow is simple: after virtio discovery and feature negotiation, the driver posts receive buffers and the device fills them with random bytes.

## Dependencies
Depends on `linux/virtio_ids.h` and `linux/virtio_config.h`.

## Integration points
Used by virtio RNG drivers, entropy collection paths, and VMM RNG backends that source randomness for guests.

## Risks
The lack of local structure reduces ABI risk, but runtime security depends on entropy quality, blocking behavior, and not exposing predictable host data.

## Test/build signals
Build signal is header inclusion. Runtime signals include device probe, entropy reads through `/dev/hwrng` or kernel RNG integration, and sustained buffer refill tests.
