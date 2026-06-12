# Research: sources/linux/fs/qnx6/Kconfig

## Purpose
This Kconfig file defines read-only QNX6 filesystem support and an optional debugging switch.

## Important APIs/Data Structures
The primary symbol is `QNX6FS_FS`, a tristate depending on `BLOCK && CRC32` and selecting `BUFFER_HEAD`. `QNX6FS_DEBUG` is a bool depending on `QNX6FS_FS`.

## Control Flow
Enabling `QNX6FS_FS` causes the adjacent Makefile to build the QNX6 object. Enabling `QNX6FS_DEBUG` adds debug output compilation flags through the Makefile.

## Dependencies
The declared dependencies match source usage: block-device mounting, buffer-head reads for superblocks and indirect blocks, and CRC32 for superblock checksum validation.

## Integration Points
The symbols control `inode.c`, `dir.c`, `namei.c`, and `super_mmi.c` as a read-only filesystem module named `qnx6`. `QNX6FS_DEBUG` affects debug code paths such as superblock dumping.

## Risks
The help text stresses read-only behavior; enabling the driver does not provide write support. Debug output should remain off for normal users due to verbosity.

## Test/Build Signals
Configuration should expose QNX6 only with block and CRC32 support, select `BUFFER_HEAD`, and build cleanly both with and without `QNX6FS_DEBUG`.
