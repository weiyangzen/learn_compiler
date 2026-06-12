# Research: sources/linux/fs/ntfs/bitmap.h

## Purpose
`bitmap.h` declares NTFS bitmap operations and provides inline convenience wrappers for setting and clearing bit runs or single bits.

## Important APIs/data structures
- Declares `ntfs_trim_fs` and the internal-capable `__ntfs_bitmap_set_bits_in_run`.
- Provides `ntfs_bitmap_set_bits_in_run`, `ntfs_bitmap_set_run`, `ntfs_bitmap_clear_run`, `ntfs_bitmap_set_bit`, and `ntfs_bitmap_clear_bit`.
- Uses VFS `struct inode`, `struct fstrim_range`, and NTFS `struct ntfs_volume`.

## Control flow
- Public inline wrappers normalize common operations to `__ntfs_bitmap_set_bits_in_run(..., is_rollback=false)`.
- Single-bit helpers are just one-bit run operations.

## Dependencies
- Includes `<linux/fs.h>` and `volume.h`.
- Depends on `bitmap.c` for the real mutation and trim implementations.

## Integration points
- Intended for cluster allocator/free-space code and any NTFS metadata code that manipulates bitmap attributes.
- The public wrapper hides rollback internals from normal callers.

## Risks
- The interface accepts signed 64-bit bit positions/counts and an unconstrained value at the internal function; callers should use the wrappers unless rollback is truly needed.
- No locking requirements are documented in the header; callers need to coordinate bitmap inode/page-cache serialization externally.

## Test/build signals
- Build should verify inline wrappers compile in all users with the available `struct inode` definition.
- Functional coverage should exercise set/clear run and bit helpers through allocator operations rather than only the internal function.
