# Research: sources/linux/fs/xfs/scrub/ino_bitmap.h

## Purpose
`ino_bitmap.h` provides a type-oriented wrapper around `xbitmap64` for tracking individual XFS inode numbers.

## Important APIs/Data Structures
`struct xino_bitmap` embeds `struct xbitmap64 inobitmap`. Inline helpers include `xino_bitmap_init`, `xino_bitmap_destroy`, `xino_bitmap_set`, and `xino_bitmap_test`.

## Control Flow
Callers initialize the bitmap, mark an inode present with `xino_bitmap_set`, test one inode with `xino_bitmap_test`, and destroy the bitmap when done. The test helper constrains the queried range length to one inode.

## Dependencies
The wrapper depends on the generic scrub bitmap implementation and XFS `xfs_ino_t` type.

## Integration Points
Scrub or repair code that needs a set of inode numbers can use this instead of raw `xbitmap64`, reducing accidental key-space confusion with blocks or dablks.

## Risks
The bitmap does not validate whether an inode number exists in the filesystem. It only tracks numeric keys; callers must handle allocation state, generation, and AG validity separately.

## Test/Build Signals
Header-level build checks ensure `xbitmap64` APIs match. Runtime users should test set/test behavior for isolated inodes, adjacent inodes, and destruction of populated bitmaps.
