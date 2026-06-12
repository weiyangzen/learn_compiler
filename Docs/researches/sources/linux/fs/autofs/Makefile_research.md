# Research: sources/linux/fs/autofs/Makefile

## Purpose
This Makefile wires the autofs filesystem implementation into the kernel build. It maps the Kconfig option to the composite autofs object and lists the source objects that form the module/built-in unit.

## Important APIs/Data Structures
- `obj-$(CONFIG_AUTOFS_FS) += autofs4.o` includes the composite object when autofs is enabled.
- `autofs4-objs` lists `init.o`, `inode.o`, `root.o`, `symlink.o`, `waitq.o`, `expire.o`, and `dev-ioctl.o`.

## Control Flow
There is no runtime control flow. Kbuild expands `autofs4-objs` into a linked composite object and includes it according to the tristate value of `CONFIG_AUTOFS_FS`.

## Dependencies
The Makefile depends on Kbuild composite-object conventions and the source files named in `autofs4-objs`. `CONFIG_AUTOFS_FS` is defined by the local Kconfig entry.

## Integration Points
The listed object set combines filesystem initialization, inode/root/symlink operations, wait queue handling, expiration, and misc-device ioctl support. `dev-ioctl.o` corresponds to `sources/linux/fs/autofs/dev-ioctl.c`, while declarations shared across these objects live in `autofs_i.h`.

## Risks
Object ordering can matter for init/exit symbols and module linkage. Omitting a source from `autofs4-objs` would produce unresolved symbols or silently remove required behavior. The composite name remains `autofs4.o` even though Kconfig presents modern autofs v3/v4/v5 support, so renaming would affect module/build expectations.

## Test/Build Signals
Build validation should compile autofs built-in and as a module. Link failures around `autofs_dev_ioctl_init`, filesystem operations, wait queues, or expiration helpers would point to object-list drift.
