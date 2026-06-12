# Research: sources/linux/fs/qnx4/Kconfig

## Purpose
This Kconfig file defines the read-only QNX4 filesystem option.

## Important APIs/Data Structures
The single symbol is `QNX4FS_FS`, a tristate option. It depends on `BLOCK` and selects `BUFFER_HEAD`, matching the implementation's block-device and buffer-head based reads.

## Control Flow
Selecting `QNX4FS_FS` enables the qnx4 object through the adjacent Makefile. Built-in and module builds are both allowed by the tristate setting.

## Dependencies
The declared dependencies are block-device support and buffer-head support. The help text identifies the module name as `qnx4` and states the driver is read-only.

## Integration Points
The symbol controls compilation of `inode.c`, `dir.c`, `namei.c`, and `bitmap.c` into the qnx4 filesystem module.

## Risks
The help text says QNX4 and QNX6, but this directory's implementation is specifically QNX4. The driver is read-only, so configurations expecting write support would be mismatched.

## Test/Build Signals
Configuration should expose `QNX4FS_FS` only when `BLOCK` is available, select `BUFFER_HEAD`, and build a `qnx4` module or built-in filesystem when enabled.
