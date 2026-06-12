# Research: sources/linux/fs/affs/Makefile

## Purpose
Defines how AFFS source files are linked into the `affs.o` filesystem object.

## Important APIs/data structures
- `obj-$(CONFIG_AFFS_FS) += affs.o` gates compilation on the Kconfig symbol.
- `affs-objs` lists `super.o`, `namei.o`, `inode.o`, `file.o`, `dir.o`, `amigaffs.o`, `bitmap.o`, and `symlink.o`.

## Control flow
The kernel build system expands `affs-objs` into component objects and links them into `affs.o` when `CONFIG_AFFS_FS` is enabled.

## Dependencies
Depends on `CONFIG_AFFS_FS` from Kconfig and kbuild's composite object rules. A commented `ccflags-y` line indicates optional local debug compilation.

## Integration points
The object list maps directly to the AFFS implementation files in this work item. `super.o` registers the filesystem and references operations implemented by the other objects.

## Risks
Adding a source file without updating `affs-objs` causes unresolved symbols or missing behavior. Removing one can break cross-file APIs declared in `affs.h`.

## Test/build signals
`make fs/affs/` or a kernel build with `CONFIG_AFFS_FS=m/y` should compile and link `affs.o` from the listed objects.
