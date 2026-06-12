# Research: sources/linux/fs/nilfs2/Makefile

## Purpose
The NILFS2 `Makefile` maps the `CONFIG_NILFS2_FS` Kconfig option to the `nilfs2.o` composite object and lists every object file linked into the NILFS2 filesystem implementation.

## Important APIs/Data Structures
- `obj-$(CONFIG_NILFS2_FS) += nilfs2.o` connects the Kconfig option to the build.
- `nilfs2-y` lists component objects: inode, file, directory, superblock, namei, page, metadata file, bmap, btree, direct mapping, DAT, recovery, filesystem-global state, segment buffer, segment construction, checkpoint file, segment usage file, ifile, allocator, GC inode, ioctl, and sysfs code.

## Control Flow
There is no runtime control flow. Kbuild expands `nilfs2-y` into a composite object when `CONFIG_NILFS2_FS` is enabled. If the option is modular, the composite object becomes the `nilfs2` module.

## Dependencies
This file depends on Kbuild syntax and on the presence of all listed `.c` files. It is gated by `CONFIG_NILFS2_FS`, which is defined in the neighboring `Kconfig`.

## Integration Points
- `alloc.o` and `bmap.o` from this work item are part of the `nilfs2-y` link set.
- The object list connects allocator and block mapping code with metadata file, DAT, btree/direct mapping, segment, recovery, inode, and sysfs components.
- Kconfig dependency selections must provide infrastructure needed by these objects.

## Risks
- Omitting an object from `nilfs2-y` can produce unresolved symbols or missing runtime functionality.
- Reordering usually should not matter for a composite object, but stale entries or renamed files immediately break builds.
- Build coverage must include module mode as well as built-in mode because composite object handling differs.

## Test/Build Signals
- `CONFIG_NILFS2_FS=y` should link NILFS2 into the kernel image.
- `CONFIG_NILFS2_FS=m` should produce a loadable `nilfs2` module containing the listed objects.
- Touching allocator or bmap APIs should trigger rebuilds of `alloc.o`, `bmap.o`, and dependent NILFS2 objects.
