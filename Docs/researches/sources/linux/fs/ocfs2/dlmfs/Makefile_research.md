# Research: sources/linux/fs/ocfs2/dlmfs/Makefile

## Purpose

This Makefile defines how the OCFS2 userspace DLM filesystem interface is built. It attaches the `ocfs2_dlmfs.o` composite object to `CONFIG_OCFS2_FS` and declares that the composite is made from `userdlm.o` and `dlmfs.o`.

## Important APIs/Data Structures

- `obj-$(CONFIG_OCFS2_FS) += ocfs2_dlmfs.o` selects the dlmfs object whenever OCFS2 filesystem support is enabled.
- `ocfs2_dlmfs-objs := userdlm.o dlmfs.o` tells kbuild to link the userspace-DLM locking implementation and the VFS filesystem implementation into one module/object.

## Control Flow

There is no runtime control flow in this file. At build time, kbuild evaluates `CONFIG_OCFS2_FS`; if enabled, it compiles `userdlm.c` and `dlmfs.c`, links them into `ocfs2_dlmfs.o`, and includes that object in the OCFS2 build.

## Dependencies

- Depends on Linux kbuild variable conventions for composite objects.
- Depends on the source files `sources/linux/fs/ocfs2/dlmfs/userdlm.c` and `sources/linux/fs/ocfs2/dlmfs/dlmfs.c`.
- Depends indirectly on OCFS2 stack glue, DLM APIs, and cluster infrastructure required by those two object files.

## Integration Points

- Connects the dlmfs VFS implementation and the user-DLM helper implementation into a single build artifact.
- Uses `CONFIG_OCFS2_FS` rather than a separate dlmfs-specific config symbol in this snapshot, so dlmfs build availability tracks OCFS2 filesystem configuration.

## Risks

- Any missing object in `ocfs2_dlmfs-objs` causes link failures for symbols shared between `dlmfs.c` and `userdlm.c`, such as `user_dlm_worker`.
- Because selection is tied directly to `CONFIG_OCFS2_FS`, build variants that want OCFS2 without dlmfs or dlmfs as a separately controlled module would require Makefile/Kconfig changes outside this file.

## Test/Build Signals

- The primary signal is a kernel build with `CONFIG_OCFS2_FS=y` or `m` that compiles and links `ocfs2_dlmfs.o`.
- Link-time checks should confirm `dlmfs.c` resolves user-DLM functions and `userdlm.c` resolves the exported `user_dlm_worker` symbol from the composite.
