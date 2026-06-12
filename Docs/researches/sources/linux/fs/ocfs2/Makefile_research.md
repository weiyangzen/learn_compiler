# Research: sources/linux/fs/ocfs2/Makefile

## Purpose
The OCFS2 `Makefile` maps Kconfig options to build objects. It defines the core OCFS2 composite object, stack glue objects, optional clustering backends, and subdirectory builds.

## Important APIs/Data Structures
- `ccflags-y := -I$(src)` adds the OCFS2 source directory to the include path.
- `obj-$(CONFIG_OCFS2_FS)` builds `ocfs2.o` and `ocfs2_stackglue.o`.
- `obj-$(CONFIG_OCFS2_FS_O2CB)` builds `ocfs2_stack_o2cb.o` and the `dlm/` subdirectory.
- `obj-$(CONFIG_OCFS2_FS_USERSPACE_CLUSTER)` builds `ocfs2_stack_user.o`.
- `ocfs2-objs` lists the core filesystem object members, including allocation, aops, block checking, dcache, dir, dlm glue, export, extent maps, file, heartbeat, inode, ioctl, journal, local allocation, locks, mmap, namei, refcount, reservations, move extents, resize, slot map, suballocation, super, symlink, sysfile, uptodate, quota, xattr, `acl.o`, and filecheck.
- `cluster/` is always built with `OCFS2_FS` for masklog support.

## Control Flow
Kbuild expands the `obj-*` and composite object variables based on configuration values. When `CONFIG_OCFS2_FS` is enabled, the listed `ocfs2-objs` are linked into `ocfs2.o`, and stack glue plus cluster support are included. Optional stack backends are compiled only when their corresponding Kconfig symbols are enabled.

## Dependencies
This Makefile depends on Kbuild conventions and the Kconfig symbols defined in `sources/linux/fs/ocfs2/Kconfig`. It also depends on all listed source files being present in the OCFS2 directory or subdirectories.

## Integration Points
- Includes `acl.o`, tying the ACL implementation to the core OCFS2 object whenever OCFS2 is built.
- Builds `ocfs2_stackglue.o` with the core filesystem, while O2CB and userspace clustering are separate selectable backends.
- Delegates to `dlmfs/`, `cluster/`, and optionally `dlm/` subdirectories.

## Risks
- Adding or removing source files without updating `ocfs2-objs` will cause missing symbol or dead-code build issues.
- `cluster/` is always built with OCFS2 because masklog needs it; this may surprise attempts to minimize build scope.
- Optional clustering objects must match runtime selection expectations described in Kconfig.

## Test/Build Signals
- Build OCFS2 with each clustering combination to ensure object lists are complete.
- Confirm `acl.o` links cleanly with xattr, inode, journal, and lock dependencies.
- Module and built-in builds should both be checked because `OCFS2_FS` is tristate.
