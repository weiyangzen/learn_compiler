# Research: sources/linux/fs/fuse/Makefile

## Purpose
The FUSE Makefile maps Kconfig symbols to object files and defines the composition of the core `fuse.o`, `cuse.o`, and `virtiofs.o` build targets.

## Important APIs and Data Structures
The important build variables are `obj-$(CONFIG_FUSE_FS)`, `obj-$(CONFIG_CUSE)`, `obj-$(CONFIG_VIRTIO_FS)`, `fuse-y`, and conditional `fuse-$(CONFIG_...)` additions. `ccflags-y = -I$(src)` ensures local trace headers are visible.

## Control Flow
When `CONFIG_FUSE_FS` is enabled, the build emits `fuse.o` from the list in `fuse-y`. `trace.o` is intentionally first so ftrace errors surface earlier. The core list includes device, directory, file, inode, control, xattr, ACL, readdir, ioctl, and iomode objects. Optional features append `dax.o`, `passthrough.o` plus `backing.o`, `sysctl.o`, and `dev_uring.o`. `CONFIG_CUSE` builds `cuse.o`; `CONFIG_VIRTIO_FS` builds `virtiofs.o` from `virtio_fs.o`.

## Dependencies
This file depends on symbols declared in `Kconfig` and on the source files present in the FUSE directory. It also depends on local include path handling for generated or local trace event definitions.

## Integration Points
The object composition here determines whether APIs in files such as `backing.c`, `dax.c`, and `dev_uring.c` are linked into the core FUSE module. It is the build bridge between feature configuration and runtime availability.

## Risks
Ordering can matter for trace diagnostics. Missing conditional objects will create unresolved references when C code expects a feature implementation. Over-including optional objects could expose code without the Kconfig dependency guarantees.

## Test/Build Signals
Primary signals are successful incremental and clean builds across FUSE feature combinations. Link errors around optional APIs, trace include failures, or module composition differences are the most direct failures this file can introduce.
