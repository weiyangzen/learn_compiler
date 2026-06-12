# Research: sources/linux/fs/notify/inotify/Makefile

## Purpose
The inotify Makefile declares the object files that implement userspace inotify when `CONFIG_INOTIFY_USER` is enabled.

## Important APIs/Data Structures
It contributes `inotify_fsnotify.o` and `inotify_user.o` to the build through `obj-$(CONFIG_INOTIFY_USER)`.

## Control Flow
There is no runtime control flow. At build time, Kbuild includes the two objects only when the config symbol evaluates to enabled.

## Dependencies
It depends on Kbuild and the `CONFIG_INOTIFY_USER` symbol declared by the adjacent Kconfig file. The object files depend on fsnotify core symbols.

## Integration Points
This file links the inotify backend adapter and userspace syscall/fd implementation into the kernel or module build controlled by the surrounding fs notify build.

## Risks
Missing either object breaks the inotify implementation: `inotify_user.o` provides syscalls/fops, while `inotify_fsnotify.o` provides backend ops and event allocation/freeing. Object ordering is not the core issue, but both must be present for symbol resolution.

## Test/Build Signals
The main signal is a successful kernel build with `CONFIG_INOTIFY_USER=y`. Link errors for `inotify_fsnotify_ops`, syscall helpers, or fdinfo hooks would indicate Makefile/config drift.
