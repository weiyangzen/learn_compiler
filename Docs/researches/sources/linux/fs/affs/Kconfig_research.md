# Research: sources/linux/fs/affs/Kconfig

## Purpose
Defines the build-time configuration entry for Amiga FFS/AFFS filesystem support.

## Important APIs/data structures
- `config AFFS_FS` is a tristate option named "Amiga FFS file system support".
- It depends on `BLOCK` and selects `BUFFER_HEAD` and `LEGACY_DIRECT_IO`.

## Control flow
Kconfig has declarative dependency flow: enabling `AFFS_FS` makes the block-buffer and legacy direct-I/O infrastructure available and allows the Makefile to build `affs.o`.

## Dependencies
Depends on the kernel block layer. The selected symbols reflect the implementation's use of buffer heads and direct I/O helpers in `file.c`.

## Integration points
The top-level filesystem Kconfig includes this option, and `sources/linux/fs/affs/Makefile` consumes `CONFIG_AFFS_FS` to build the module or built-in object.

## Risks
The help text says Amiga floppies are not supported due to controller incompatibility and that the driver reads/writes FFS partitions and UAE disk files. Dependency drift is possible if AFFS direct I/O or buffer-head usage changes.

## Test/build signals
Configuration tests should cover `AFFS_FS=n`, `m`, and `y`. Successful `m` builds produce an `affs` module; enabling the option should also make selected dependencies visible in build configuration.
