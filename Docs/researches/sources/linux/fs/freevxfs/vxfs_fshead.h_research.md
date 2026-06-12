# Research: sources/linux/fs/freevxfs/vxfs_fshead.h

## Purpose
This header defines the on-disk VxFS fileset header structure used to locate inode-list metadata.

## Important APIs/Data Structures
The key data structure is `struct vxfs_fsh`, including fields such as `fsh_version`, `fsh_fsindex`, `fsh_ninodes`, `fsh_nau`, `fsh_maxinode`, `fsh_iauino`, `fsh_ilistino[]`, and `fsh_lctino`.

## Control Flow
There is no executable control flow. `vxfs_fshead.c` copies this structure from disk and converts selected fields through the superblock byte-order helpers.

## Dependencies
The structure uses VxFS fixed-endian integer typedefs from `vxfs.h`, so consumers must include the superblock definitions and apply byte-order conversion.

## Integration Points
Fileset header parsing is part of mount setup. The `fsh_ilistino[]` values integrate with `vxfs_blkiget()` and `vxfs_stiget()` to populate `vsi_stilist` and `vsi_ilist`.

## Risks
The header explicitly models only the fields needed by the Linux driver and notes that additional fields vary across VxFS versions and ports. Consumers must not assume the structure covers the entire on-disk header.

## Test/Build Signals
Build signals are inclusion by `vxfs_fshead.c`. Runtime signals include correct extraction of primary and structural inode-list inode numbers from mounted VxFS images.
