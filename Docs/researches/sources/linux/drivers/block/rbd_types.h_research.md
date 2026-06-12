# Research: sources/linux/drivers/block/rbd_types.h

## Purpose
Defines shared RBD on-disk and naming constants used by the kernel RBD client, especially for object naming, feature-related metadata flags, and the legacy format-1 header layout.

## Important APIs/Data Structures
- Naming macros for format 2 images: `RBD_HEADER_PREFIX`, `RBD_OBJECT_MAP_PREFIX`, `RBD_ID_PREFIX`, and `RBD_V2_DATA_FORMAT`.
- Lock-related constants: `RBD_LOCK_NAME`, `RBD_LOCK_TAG`, `RBD_LOCK_COOKIE_PREFIX`.
- `enum rbd_notify_op`: notification opcodes for acquired lock, released lock, request lock, and header update.
- Object-map state constants: `OBJECT_NONEXISTENT`, `OBJECT_EXISTS`, `OBJECT_PENDING`, `OBJECT_EXISTS_CLEAN`.
- Feature-state flags: `RBD_FLAG_OBJECT_MAP_INVALID`, `RBD_FLAG_FAST_DIFF_INVALID`.
- Legacy format-1 definitions: `RBD_SUFFIX`, `RBD_V1_DATA_FORMAT`, `RBD_DIRECTORY`, `RBD_INFO`, object-order bounds, and header signature/version strings.
- Packed on-disk structs: `struct rbd_image_snap_ondisk` and `struct rbd_image_header_ondisk`.

## Control Flow
This header has no runtime control flow by itself. Its main role is to constrain how `rbd.c` constructs object names, interprets watch/lock notifications, and decodes legacy on-disk image metadata. Toolchain control flow is effectively compile-time: the constants and struct layouts are consumed by the driver wherever it needs image-format interoperability.

## Dependencies
- `<linux/types.h>` for fixed-width integer and little-endian types.
- Consumers in the RBD driver that need stable object names and packed metadata layouts.

## Integration Points
- The object-name prefixes directly shape how the driver addresses Ceph objects for format-2 images.
- `enum rbd_notify_op` must match the encoding used in watch/notify payloads handled by the RBD driver.
- The packed format-1 header structs are an ABI boundary between the kernel client and existing RBD metadata objects stored in Ceph.
- Object-map state constants are shared between local optimization logic and on-cluster object-map updates.

## Risks
- Any change to these constants or packed layouts is ABI-sensitive; even a seemingly small edit can break interoperability with existing images or peers.
- The format strings and prefixes are duplicated knowledge about storage layout. Drift between this header and the rest of the Ceph ecosystem would manifest as missing objects rather than obvious type errors.
- Packed legacy header structs rely on exact byte layout and little-endian fields, so misuse on decode paths can create subtle corruption or validation failures.

## Test/Build Signals
- Build signals are indirect: compile success in `rbd.c` and any other consumers proves the names and enums remain usable.
- Runtime signals show up when mapping images: object lookups, watch-notify decoding, lock naming, and legacy-header parsing all depend on this header’s constants being correct.
- Compatibility testing across format-1 and format-2 images is the main validation signal for this file.
