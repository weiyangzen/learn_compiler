# Research: sources/linux/block/partitions/mac.h

## Purpose
Provides structure definitions and constants for Macintosh partition-table parsing. It is the metadata contract consumed by `mac.c`.

## Important APIs/Data Structures
- `MAC_PARTITION_MAGIC`, `MAC_DRIVER_MAGIC`: signatures for partition entries and driver descriptors.
- `APPLE_AUX_TYPE`: canonical type string used to recognize A/UX or Unix-style partitions.
- `struct mac_partition`: partition-map record with block ranges, names, type strings, boot fields, and processor tag.
- `struct mac_driver_desc`: block-0 descriptor containing block size and disk block count.
- `MAC_STATUS_BOOTABLE`: flag used for PowerMac bootability scoring.

## Control Flow
No executable logic lives here, but `mac.c` relies on these definitions to validate the first partition entry, walk the map, compute sector ranges, and inspect boot/type metadata.

## Dependencies
- Uses big-endian integer kernel types.
- Included only by the Macintosh partition parser.

## Integration Points
- Couples the parser to the Apple on-disk partition schema.
- The structure fields support both generic partition publication and platform-specific boot-part scoring.

## Risks
- Packed field interpretation is implicit in the parser; any mismatch between the header layout and disk format would corrupt offsets, names, or status evaluation.
- The file intentionally defines only the fields the kernel needs, so future consumers should not assume it is a full Apple partition-map model.

## Test/Build Signals
- Build-only artifact with no direct runtime behavior.
- Validation happens through `mac.c` reading real or synthetic partition maps using these layouts.
