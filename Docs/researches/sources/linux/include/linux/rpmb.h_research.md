# Research: sources/linux/include/linux/rpmb.h

## Purpose
This header defines the Replay Protected Memory Block class interface for storage devices that expose authenticated RPMB access.

## Important APIs/Data Structures
`enum rpmb_type` distinguishes eMMC, UFS, and NVMe backends. `struct rpmb_descr` describes a backend, including `route_frames`, device ID, reliable write count, and capacity. `struct rpmb_dev` wraps a device, id, list node, and descriptor. `struct rpmb_frame` models the 512-byte RPMB wire frame with big-endian counters, address, block count, result, and request/response fields. APIs include `rpmb_dev_get()`, `rpmb_dev_put()`, `rpmb_dev_find_device()`, interface register/unregister, device register/unregister, and `rpmb_route_frames()`.

## Control Flow
Storage backends register an `rpmb_dev` with a descriptor and frame-routing callback. Clients find or hold devices, build RPMB request frames, route them through the backend, and parse response frames. Disabled `CONFIG_RPMB` builds return `NULL`, `-EOPNOTSUPP`, or no-op stubs.

## Dependencies
The header depends on device model types and basic integer types. It also uses list heads, class interfaces, and big-endian integer annotations from surrounding kernel headers.

## Integration Points
eMMC, UFS, and NVMe drivers provide RPMB devices. Secure storage, trusted execution, and key-provisioning users can discover an RPMB device and exchange authenticated frames through this abstraction.

## Risks
RPMB frame layout is security-sensitive and must remain exactly 512 bytes with correct endian fields. The device ID is used for authentication-key derivation, so lifetime and identity stability matter. Disabled stubs can hide missing RPMB support until runtime.

## Test/Build Signals
Build with `CONFIG_RPMB` enabled and disabled. Runtime tests should cover device registration, class-interface callbacks, frame routing, write-counter reads, authenticated writes/reads, result reads, and backend error propagation.
