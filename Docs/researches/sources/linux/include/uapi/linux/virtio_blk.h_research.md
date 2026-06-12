# Research: sources/linux/include/uapi/linux/virtio_blk.h

## Purpose

`virtio_blk.h` defines the virtio block device ABI: feature bits, configuration space, request header layout, command types, zoned block extensions, discard/write-zeroes/secure-erase descriptors, and status codes.

## Important APIs/Data Structures

- Feature bits cover max segment size/count, geometry, read-only, block size, topology, multiqueue, discard, write zeroes, secure erase, and zoned block support.
- Legacy feature bits include barrier, SCSI passthrough, flush/writeback cache, and config writeback mode.
- `struct virtio_blk_config` contains capacity, size/segment limits, geometry, block size, topology, writeback cache mode, queue count, discard/write-zeroes/secure-erase limits, and zoned characteristics.
- Command type constants include read/write directions, flush, get ID, discard, write zeroes, secure erase, zone append/report/open/close/finish/reset/reset-all, and legacy barrier/SCSI command flags.
- `struct virtio_blk_outhdr` is the leading request header for virtqueue requests.
- Zoned ABI includes model/type/state constants, `struct virtio_blk_zone_descriptor`, and `struct virtio_blk_zone_report`.
- `struct virtio_blk_discard_write_zeroes` describes sector ranges and flags.
- Status codes include OK, generic I/O error, unsupported, and zoned-specific failures.

## Control Flow

Drivers negotiate features, read config fields gated by negotiated bits, then submit virtqueue requests beginning with `virtio_blk_outhdr`, followed by command-specific payload/data and ending with a status byte. Zoned devices add command flows for reporting zone descriptors and managing zone state transitions. Discard, write zeroes, and secure erase use range descriptors with sector counts and alignment limits from config.

## Dependencies

The header includes `<linux/types.h>`, `<linux/virtio_ids.h>`, `<linux/virtio_config.h>`, and `<linux/virtio_types.h>`. It mixes `__virtio*` types for virtio-endian fields and `__le*` types for specific request payloads.

## Integration Points

- Guest block drivers and host/device implementations consume this ABI.
- Multiqueue integrates with virtio queue setup through `num_queues`.
- Discard/write-zeroes/secure-erase integrate with block-layer provisioning and data removal semantics.
- Zoned fields integrate with host-managed or host-aware zoned block semantics.

## Risks

Many config fields are valid only when the matching feature is negotiated. Command `type` uses both values and legacy flags, and comments warn that some combinations are invalid. Sector units are 512 bytes even when logical block size differs. Zoned devices have stricter alignment and resource limits. Legacy SCSI/barrier paths must be guarded by `VIRTIO_BLK_NO_LEGACY` and feature negotiation.

## Test/Build Signals

Build validation should include UAPI compilation with and without legacy guards. Runtime tests should cover feature negotiation, config reads, simple read/write/flush/get-id requests, multiqueue behavior, discard/write-zeroes/secure-erase alignment limits, and zoned report/state command status paths.
