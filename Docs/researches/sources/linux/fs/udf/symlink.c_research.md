# Research: sources/linux/fs/udf/symlink.c

## Purpose
`symlink.c` decodes UDF symbolic-link path components into Linux pathname strings and provides the symlink inode and address-space operations used by VFS readlink/getattr paths.

## Important APIs/Data Structures
- `udf_pc_to_char()` converts a sequence of UDF `pathComponent` records into a slash-delimited pathname.
- `udf_symlink_filler()` loads symlink data into a folio for `page_get_link()`.
- `udf_symlink_getattr()` reports the decoded symlink length rather than raw encoded `i_size`.
- `udf_symlink_aops` and `udf_symlink_inode_operations` expose read-folio, get-link, and getattr hooks.

## Control Flow
Symlink reads reject encoded data larger than one block. Inline symlinks read from `i_data + i_lenEAttr`; external symlinks read block zero via `udf_bread()`. The encoded byte stream is passed to `udf_pc_to_char()`, which handles root/current/parent/name components, converts component names with `udf_get_filename()`, appends separators, and null-terminates the result.

`getattr` fills standard attributes, reads the decoded folio, and overrides `stat->size` with `strlen()` of the decoded string to match readlink expectations.

## Dependencies
This file depends on UDF inode private allocation type, UDF filename conversion, buffer-head-backed file reads, Linux folio/page symlink helpers, and VFS getattr conventions.

## Integration Points
`namei.c` creates symlinks using the inverse `pathComponent` encoding and assigns `udf_symlink_aops` and `udf_symlink_inode_operations`. Inode loading in the wider UDF code installs these operations for symlink inodes.

## Risks
The decoder assumes symlink data fits in one filesystem block and returns `-ENAMETOOLONG` otherwise. Malformed component lengths can produce `-EIO`. Component type 1 with nonzero identifier is ignored as an implementation-defined location. The decoded length reported by getattr requires a successful folio read and may differ from raw encoded size.

## Test/Build Signals
Runtime coverage should include absolute paths, repeated slashes, `.`, `..`, long component names, inline symlinks, external-block symlinks, malformed component lengths, and oversized encoded symlinks. Build coverage comes from VFS folio, page symlink, and UDF filename conversion APIs.

