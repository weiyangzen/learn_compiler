# Research: sources/linux/include/uapi/linux/virtio_fs.h

## Purpose

`virtio_fs.h` defines the virtio filesystem device config ABI. It advertises the filesystem tag and request queue count, plus the shared-memory capability ID used for the DAX/cache window.

## Important APIs/Data Structures

- `struct virtio_fs_config` contains a fixed 36-byte UTF-8, non-NUL-terminated/padded filesystem tag and a little-endian request queue count.
- `VIRTIO_FS_SHMCAP_ID_CACHE` identifies the cache region in `virtio_pci_shm_cap`.

## Control Flow

A guest driver negotiates virtio features, reads the config tag to identify the filesystem to mount, reads `num_request_queues`, and configures virtqueues accordingly. If shared memory is exposed, the driver uses the cache shared-memory capability ID to locate the DAX/cache window.

## Dependencies

The header includes `<linux/types.h>`, `<linux/virtio_ids.h>`, `<linux/virtio_config.h>`, and `<linux/virtio_types.h>`.

## Integration Points

- Used by virtio-fs guest drivers and host vhost-user/virtio-fs implementations.
- Integrates with generic virtio PCI shared memory capabilities through `VIRTIO_FS_SHMCAP_ID_CACHE`.
- Queue count integrates with multiqueue filesystem request dispatch.

## Risks

The tag is fixed-size, padded, and not necessarily NUL-terminated, so string handling must be bounded. Queue count is little-endian and must be validated against available virtqueues. Shared memory use must match the advertised capability and cache coherency rules.

## Test/Build Signals

Build tests should compile this header with the generic virtio headers. Runtime tests should verify exact tag handling, queue-count negotiation, mount selection by tag, and shared-memory cache capability discovery.
