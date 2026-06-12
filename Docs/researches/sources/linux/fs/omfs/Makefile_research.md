# Research: sources/linux/fs/omfs/Makefile

## Purpose
This Makefile wires the OMFS filesystem into the kernel build. It builds one composite `omfs.o` object when `CONFIG_OMFS_FS` is enabled.

## Important APIs and Data Structures
- `obj-$(CONFIG_OMFS_FS) += omfs.o` connects the Kconfig symbol to the build.
- `omfs-y := bitmap.o dir.o file.o inode.o` lists the implementation objects that are linked into the composite filesystem object.

## Control Flow
- Kbuild evaluates `CONFIG_OMFS_FS`.
- If enabled, it compiles `bitmap.c`, `dir.c`, `file.c`, and `inode.c`, then links them into `omfs.o`.
- If configured as a module, the composite object becomes the OMFS module.

## Dependencies
- Depends on the Kbuild composite-object mechanism.
- Relies on `Kconfig` selecting the buffer-head and CRC dependencies needed by the source files.

## Integration Points
- The object list mirrors the functional split in `omfs.h`: bitmap allocation, directory operations, file/extent operations, and inode/superblock/module operations.
- The final `omfs.o` exports the filesystem registration defined in `inode.c`.

## Risks
- Adding new OMFS source files without updating `omfs-y` would compile declarations but omit implementations at link time.
- Removing or renaming any listed object requires synchronized changes in `omfs.h` declarations and Kbuild.

## Test and Build Signals
- A successful OMFS build should compile all four listed object files and link the composite object without unresolved OMFS symbols.
- Module builds should produce an `omfs` module when `CONFIG_OMFS_FS=m`.
