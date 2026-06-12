# Research: sources/linux/fs/jfs/jfs_types.h

## Purpose

`jfs_types.h` defines foundational JFS scalar IDs and compact on-disk helper structures. It supplies transaction/lock ID types, JFS time representation, physical/data extent descriptor helpers, directory component names, and DASD accounting accessors.

## Important APIs/Data Structures

- `tid_t` and `lid_t` are 16-bit transaction and lock identifiers.
- `struct timestruc_t` stores little-endian seconds and nanoseconds for on-disk JFS timestamps.
- Bit constants include `LEFTMOSTONE`, `HIGHORDER`, and `ONES`.
- `pxd_t` stores a physical extent descriptor: 24-bit length plus 40-bit address split across `len_addr` and `addr2`.
- Inline helpers `PXDlength()`, `PXDaddress()`, `lengthPXD()`, and `addressPXD()` encode/decode `pxd_t`.
- `struct pxdlist` stores up to `MAXTREEHEIGHT` physical extent descriptors.
- `dxd_t` stores data extent descriptor flags, byte size, and a physical location; helper macros manipulate length, address, and size.
- `struct component_name` stores a JFS Unicode name buffer and length.
- `struct dasd` and macros `DASDLIMIT`, `setDASDLIMIT`, `DASDUSED`, and `setDASDUSED` store directory DASD usage/limit counters.

## Control Flow

This header contains only inline accessors and macros. Extent-building code sets `pxd_t`/`dxd_t` fields with constructor helpers before writing disk structures or journal records. Consumers decode lengths and addresses through the accessor helpers to avoid open-coded endian and bit manipulation.

## Dependencies

The header includes Linux fixed-width types and NLS declarations. It assumes Linux endian conversion helpers are visible through the broader include context. It is intentionally low-level and is expected to be included early by other JFS headers.

## Integration Points

- Superblock, log, transaction, mount, xattr, Unicode, inode-map, block-map, and tree code use `pxd_t`, `dxd_t`, `tid_t`, `lid_t`, and `component_name`.
- `jfs_mount.c` decodes superblock PXD descriptors for log, fsck, AIM, and AIT regions.
- `jfs_logmgr.h` embeds `pxd_t` in log record descriptors.
- `jfs_xattr.h` and `jfs_txnmgr.c` use `dxd_t` for EA/ACL extent updates.

## Risks

- `pxd_t` bit packing is on-disk ABI. Incorrect masks, shifts, or endian conversions would address the wrong blocks.
- `tid_t`/`lid_t` size is coupled to transaction lock overlay layout.
- DASD macros use statement-style blocks and should be used carefully in conditional contexts.
- `component_name` owns an allocated `wchar_t` buffer; callers must pair allocation with `free_UCSname()`.

## Test/Build Signals

- Unit-style checks can round-trip `PXDlength`/`PXDaddress` and `DXD*` helpers across boundary values.
- Cross-endian or sparse checks should validate `__le*` usage.
- Filesystem mount and journal tests indirectly validate descriptor decoding for superblock and log records.
