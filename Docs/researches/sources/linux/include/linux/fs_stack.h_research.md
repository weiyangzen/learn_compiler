# Research: sources/linux/include/linux/fs_stack.h

## Purpose
`fs_stack.h` supplies helper APIs for stacked filesystems to copy inode attributes from lower layers to upper inodes.

## Important APIs/Data Structures
Declared helpers are `fsstack_copy_attr_all()` and `fsstack_copy_inode_size()`. Inline helpers copy atime only (`fsstack_copy_attr_atime()`) or all timestamp fields (`fsstack_copy_attr_times()`) between `struct inode` objects.

## Control Flow
Stacked filesystem code updates the upper inode after observing lower inode metadata changes. The inline helpers perform direct field assignment for timestamps; out-of-line helpers handle broader attributes and size.

## Dependencies
It includes `linux/fs.h` for `struct inode` and timestamp fields.

## Integration Points
Union, overlay, eCryptfs-like, or other stacked filesystem implementations can use these helpers to keep VFS-visible metadata coherent with backing files.

## Risks
Copying too much or too little metadata can expose stale mode, ownership, timestamps, or size. Callers must hold whatever inode locks their filesystem requires before copying mutable attributes.

## Test/Build Signals
Build coverage comes from stacked filesystem users. Runtime signals include stat output after lower-file changes, write/truncate propagation, and timestamp consistency tests.
