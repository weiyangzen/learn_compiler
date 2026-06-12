# Research: sources/linux/fs/adfs/dir_fplus.h

## Purpose
Defines the on-disk structures and constants for ADFS F+ variable-length directories.

## Important APIs/data structures
- `ADFS_FPLUS_NAME_LEN` sets the logical maximum filename length to 255.
- `BIGDIRSTARTNAME` and `BIGDIRENDNAME` are magic values used by header/tail validation.
- `struct adfs_bigdirheader` stores sequence/version fields, directory size, entry count, name-table size, parent object id, and directory name.
- `struct adfs_bigdirentry` stores per-object load address, exec address, length, indirect address, attributes, object name length, and object name pointer.
- `struct adfs_bigdirtail` stores end magic, sequence mirror, reserved bytes, and check byte.

## Control flow
This header has no executable control flow. Its packed, 4-byte-aligned structure definitions are consumed by `dir_fplus.c` for offset calculation, validation, iteration, and update.

## Dependencies
Depends on Linux integer/endian typedefs being available through the including ADFS headers. The layout assumes little-endian on-disk integer fields and exact packed offsets.

## Integration points
Included by `dir_fplus.c` and `super.c`. `super.c` uses `ADFS_FPLUS_NAME_LEN` when selecting F+ directory operations, and `dir_fplus.c` uses all three structures to interpret directory buffer contents.

## Risks
Any field reordering, alignment change, or type width change would corrupt on-disk interpretation. The flexible-looking `bigdirname[1]` is part of an old variable-length structure pattern and must be used only through validated size arithmetic.

## Test/build signals
Compile coverage comes from `CONFIG_ADFS_FS`. Runtime validation is indirect: F+ mounts should pass header/tail checks and list directories with long names without offset or endian errors.
