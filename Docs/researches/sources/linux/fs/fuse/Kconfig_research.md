# Research: sources/linux/fs/fuse/Kconfig

## Purpose
This Kconfig file declares the build-time feature switches for FUSE, CUSE, virtio-fs, DAX support, passthrough operations, and io-uring communication. It controls which FUSE components are compiled and what dependencies are enforced.

## Important APIs and Data Structures
The symbols are `FUSE_FS`, `CUSE`, `VIRTIO_FS`, `FUSE_DAX`, `FUSE_PASSTHROUGH`, and `FUSE_IO_URING`. They are not runtime APIs, but they gate source files and preprocessor branches throughout the FUSE subsystem.

## Control Flow
Configuration starts with `FUSE_FS`, a tristate option selecting `FS_POSIX_ACL` and `FS_IOMAP`. `CUSE` depends on `FUSE_FS`. `VIRTIO_FS` depends on `FUSE_FS` and selects `VIRTIO`. `FUSE_DAX` is a bool depending on `VIRTIO_FS`, `FS_DAX`, and `DAX`, selecting `INTERVAL_TREE`. `FUSE_PASSTHROUGH` depends on `FUSE_FS` and selects `FS_STACK`. `FUSE_IO_URING` depends on `FUSE_FS` and `IO_URING`.

## Dependencies
The file encodes compile-time dependencies on POSIX ACL support, iomap, virtio, DAX, interval trees, filesystem stacking, and io_uring. These choices determine availability of code in `acl.c`, `dax.c`, `backing.c`, `dev_uring.c`, and related files.

## Integration Points
`sources/linux/fs/fuse/Makefile` consumes these symbols to include objects in `fuse.o`, `cuse.o`, and `virtiofs.o`. C code also uses `CONFIG_FUSE_IO_URING`, `CONFIG_FUSE_DAX`, and `CONFIG_FUSE_PASSTHROUGH` for conditional compilation and runtime ioctl gating.

## Risks
Default-y bool features can silently expand the build surface when dependencies are enabled. Incorrect dependencies could build code without required core infrastructure, such as DAX without interval trees or io-uring transport without `IO_URING`.

## Test/Build Signals
Useful signals are kernel configuration matrix builds: FUSE built-in, module, and disabled; CUSE as module; virtio-fs with and without DAX; passthrough enabled; and io-uring enabled. Kconfig dependency warnings or missing-symbol link failures indicate configuration regressions.
