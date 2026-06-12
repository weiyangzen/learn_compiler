# Research: sources/linux/fs/squashfs/Makefile

## Purpose
Declares the SquashFS object composition for kbuild. It builds the core filesystem and conditionally adds the file read strategy, decompressor threading implementation, xattr support, and compression wrappers.

## Important APIs/Data Structures
- `obj-$(CONFIG_SQUASHFS) += squashfs.o` registers the composite object.
- `squashfs-y` lists mandatory core objects: `block.o`, `cache.o`, `dir.o`, `export.o`, `file.o`, `fragment.o`, `id.o`, `inode.o`, `namei.o`, `super.o`, `symlink.o`, `decompressor.o`, and `page_actor.o`.
- `squashfs-$(CONFIG_...)` conditionally adds optional objects.

## Control Flow
kbuild evaluates the selected Kconfig symbols and folds all matching `squashfs-*` object lists into `squashfs.o`. Exactly one file read implementation and one decompressor thread implementation are expected from the Kconfig choices.

## Dependencies
Depends on Kconfig symbols defined in `Kconfig` and on the corresponding source files in the same directory. Compression wrappers depend on external kernel compression libraries selected by Kconfig.

## Integration Points
This file is the link-time bridge between Kconfig choices and the C-level references declared in `squashfs.h` and `decompressor.h`. For example, `CONFIG_SQUASHFS_FILE_DIRECT` supplies `squashfs_readpage_block()` from `file_direct.c`, while `CONFIG_SQUASHFS_FILE_CACHE` supplies it from `file_cache.c`.

## Risks
If Kconfig constraints are weakened, duplicate or missing definitions such as `squashfs_readpage_block` or `squashfs_decompressor_*` could appear at link time. Unsupported algorithm objects intentionally resolve to stub entries in `decompressor.c` when not compiled.

## Test/Build Signals
A kernel build with varied SquashFS configurations should confirm correct object inclusion. Link errors around decompressor thread ops, xattr handlers, or compressor ops indicate Makefile/Kconfig drift.
