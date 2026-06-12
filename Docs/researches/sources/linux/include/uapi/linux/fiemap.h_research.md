# Research: sources/linux/include/uapi/linux/fiemap.h

## Purpose
This header defines the generic FIEMAP ioctl data structures for mapping file logical ranges to physical extents.

## Important APIs/Data Structures
`struct fiemap` is the variable-length request/response header with start, length, flags, mapped count, extent capacity, and flexible `fm_extents`. `struct fiemap_extent` reports logical offset, physical offset, length, and `FIEMAP_EXTENT_*` flags. Request flags include `FIEMAP_FLAG_SYNC`, `FIEMAP_FLAG_XATTR`, and `FIEMAP_FLAG_CACHE`; extent flags describe last, unknown, delayed allocation, encoded, encrypted, unaligned, inline, tail-packed, unwritten, merged, and shared extents.

## Control Flow
Userspace allocates a `struct fiemap` large enough for N extents, sets the query range and count, then calls `FS_IOC_FIEMAP`. The kernel fills mapped extents and flags; callers repeat if more records are needed.

## Dependencies
It includes `linux/types.h`.

## Integration Points
It is used by `linux/fs.h` through `FS_IOC_FIEMAP`, filesystem tools, defragmenters, sparse-file inspectors, backup software, and tests that validate physical layout.

## Risks
The flexible array requires exact buffer sizing. Physical addresses may be unavailable, delayed, encoded, or shared, so callers must honor flags instead of assuming direct block readability. `FIEMAP_FLAG_CACHE` is outside `FIEMAP_FLAGS_COMPAT`, so older kernels may reject it.

## Test/Build Signals
Compile checks ensure struct visibility. Runtime tests should query sparse, inline, encrypted, reflinked, delayed-allocation, xattr, and unwritten extents and verify flag semantics across filesystems.
