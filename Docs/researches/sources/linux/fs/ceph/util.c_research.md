# Research: sources/linux/fs/ceph/util.c

## Purpose
This file contains small non-inline CephFS helper functions for file layout validation/conversion and translating Linux open flags into Ceph file modes and capability masks.

## Important APIs/Data Structures
- `ceph_file_layout_is_valid()` validates `struct ceph_file_layout` stripe and object geometry.
- `ceph_file_layout_from_legacy()` converts a legacy on-wire layout into the current layout structure.
- `ceph_file_layout_to_legacy()` converts the current layout back to the legacy representation.
- `ceph_flags_to_mode()` maps `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_DIRECTORY`, and optional `O_LAZY` into Ceph file modes.
- `ceph_caps_for_mode()` maps Ceph file modes to the MDS capability bits needed for those modes.

## Control Flow
Layout validation checks that stripe unit and object size are nonzero, aligned to `CEPH_MIN_STRIPE_UNIT`, and compatible, and that stripe count is nonzero. Legacy conversion performs endian conversion and treats an all-zero legacy layout as an unset pool ID. Flag conversion first handles directory opens as pin-only, then chooses read/write/read-write mode from `O_ACCMODE` and adds lazy mode when present. Capability conversion always includes `CEPH_CAP_PIN`, then adds read, write, and lazy I/O caps according to mode bits.

## Dependencies
The file depends on `<linux/ceph/types.h>` for layout, mode, and cap constants and on standard Linux open flag definitions via kernel headers.

## Integration Points
Mount, open, inode layout, and MDS request paths use these helpers to validate layouts, preserve compatibility with legacy layout encodings, and request the correct MDS caps for a file open mode.

## Risks
Incorrect layout validation can allow invalid striping parameters to reach OSD layout code. Legacy conversion must preserve the old all-zero sentinel behavior for pool ID. Capability translation must remain synchronized with MDS expectations; missing write caps would break writeback or metadata updates, while over-requesting caps can reduce cache coherency or increase revocation traffic.

## Test/Build Signals
Tests should cover invalid zero/unaligned layouts, object-size/stripe-unit mismatch, all-zero legacy layout conversion, pool ID round-tripping, all access-mode flag combinations, directory opens, lazy I/O mode, and expected cap masks for read, write, read-write, and pin-only modes.
