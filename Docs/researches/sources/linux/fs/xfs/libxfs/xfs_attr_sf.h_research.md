# Research: sources/linux/fs/xfs/libxfs/xfs_attr_sf.h

## Purpose

This header defines small helper structures and inline accessors for XFS shortform extended attributes, which are packed inside the inode attr fork.

## Important APIs/Data Structures

- `typedef struct xfs_attr_sf_sort` describes sortable shortform attr entries for list output. It stores original entry number, name length, value length, flags, hash, and pointers to name/value data inside the shortform buffer.
- `XFS_ATTR_SF_ENTSIZE_MAX` is the maximum name or value component size encodable by the one-byte shortform length fields.
- `xfs_attr_sf_entsize_byname` computes the packed size for a name/value pair from explicit lengths.
- `xfs_attr_sf_entsize` computes the packed size for an existing `struct xfs_attr_sf_entry`.
- `xfs_attr_sf_firstentry`, `xfs_attr_sf_nextentry`, and `xfs_attr_sf_endptr` walk the variable-length shortform attr array.

## Control Flow

Shortform attr code treats the header as followed immediately by a sequence of variable-length entries. Iteration starts at `xfs_attr_sf_firstentry`, advances by each entry's computed size, and stops at `xfs_attr_sf_endptr`, which is derived from the big-endian total size in the shortform header. Add and remove paths use the same sizing helpers to append entries or compact the array after deletion.

## Dependencies

The header relies on XFS on-disk shortform structures such as `struct xfs_attr_sf_hdr` and `struct xfs_attr_sf_entry`, endian helpers, `struct_size`, `NBBY`, and `xfs_dahash_t`. These are supplied by surrounding XFS format/platform headers included by consumers.

## Integration Points

`xfs_attr_leaf.c` uses these helpers for shortform create, find, add, replace, remove, verify, conversion to leaf, and conversion from leaf. List code can use `xfs_attr_sf_sort_t` to return shortform entries in hash order even though the packed form itself is compact rather than indexed.

## Risks

The helpers perform pointer arithmetic over variable-length data, so callers must verify the total buffer size and entry lengths before trusting on-disk data. The one-byte length limit means callers must reject names or values greater than or equal to `XFS_ATTR_SF_ENTSIZE_MAX` before adding to shortform. Incorrect `totsize` handling can make iteration run past the inode fork buffer.

## Test/Build Signals

Shortform verification tests should cover empty headers, malformed total sizes, zero-length names, oversize name/value lengths, append/remove compaction, list sorting, and conversion between shortform and leaf. Build coverage should ensure all users see consistent definitions of the packed on-disk shortform structs.
