# Research: sources/linux/include/uapi/linux/virtio_9p.h

## Purpose

`virtio_9p.h` defines the small virtio configuration ABI for 9P filesystem transport. It lets a virtio 9P device advertise a mount tag through its device config space.

## Important APIs/Data Structures

- `VIRTIO_9P_MOUNT_TAG` is feature bit 0 and indicates the mount point/tag is specified in config.
- `struct virtio_9p_config` contains `tag_len` and a flexible `tag[]` array with a non-NUL-terminated tag string. The struct is packed.

## Control Flow

There are no functions or ioctls in this header. The guest negotiates virtio features, reads the device config, uses `tag_len` to determine the length of `tag[]`, and passes the tag to the 9P filesystem client as the mount identifier.

## Dependencies

The header includes `<linux/virtio_types.h>`, `<linux/virtio_ids.h>`, and `<linux/virtio_config.h>` for virtio integer types, device IDs, and feature negotiation definitions.

## Integration Points

- Consumed by virtio 9P guest drivers and host implementations that expose a tagged 9P filesystem.
- Depends on generic virtio transport and config-space access rules.
- The non-NUL tag integrates with mount logic that must copy exactly `tag_len` bytes.

## Risks

The flexible tag is not NUL-terminated, so treating it as a C string can over-read. The packed layout and virtio endian type must be preserved. Implementations must validate `tag_len` against the actual config-space size.

## Test/Build Signals

Build validation should include UAPI compilation with virtio headers. Runtime tests should negotiate `VIRTIO_9P_MOUNT_TAG`, read a config with a known tag length, verify exact tag bytes, and reject malformed or oversized config data.
