# Research: sources/linux/include/uapi/linux/media.h

## Purpose
This header defines the Linux media controller userspace ABI for discovering media devices, entities, pads, links, interfaces, topology, and request file descriptors.

## Important APIs/data structures
- `struct media_device_info` reports driver, model, serial, bus info, media version, hardware revision, and driver version.
- Entity function macros identify DVB, I/O, sensor, tuner, audio, processing, switch/bridge, and decoder/encoder roles; legacy type aliases are retained for userspace compatibility.
- `struct media_entity_desc`, `struct media_pad_desc`, `struct media_link_desc`, and `struct media_links_enum` implement the original entity/link enumeration ABI.
- V2 topology structs (`media_v2_entity`, `media_v2_interface`, `media_v2_pad`, `media_v2_link`, `media_v2_topology`) provide packed arrays addressed by userspace pointers.
- Ioctls include device info, entity enumeration, link enumeration/setup, topology get, request allocation, and request queue/reinit.

## Control flow
Userspace opens a media device node, queries device info/version, enumerates entities and links through legacy ioctls or requests the full V2 topology, configures mutable links with `MEDIA_IOC_SETUP_LINK`, and can allocate request fds for synchronized media operations.

## Dependencies
The header depends on `linux/ioctl.h` and `linux/types.h`.

## Integration points
It integrates with V4L2, DVB, ALSA-facing media entities, camera/ISP pipelines, subdevice pad formats, media request API, and graph-aware userspace such as camera stacks.

## Risks
Legacy type aliases are preserved only to avoid breaking old applications and should not be used for new topology semantics. Packed V2 structs and userspace pointer fields require careful 32/64-bit handling. Entity function ranges are not semantic classifiers for future additions. Link flags combine state and type bits, so masking is required.

## Test/build signals
Signals include media controller ioctl tests, topology dump tests across 32/64-bit userspace, mutable link setup tests, request fd queue/reinit tests, and compatibility tests for legacy entity enumeration.
