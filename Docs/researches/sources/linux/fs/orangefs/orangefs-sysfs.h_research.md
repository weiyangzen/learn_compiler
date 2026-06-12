# Research: sources/linux/fs/orangefs/orangefs-sysfs.h

## Purpose
This header declares the OrangeFS sysfs lifecycle functions. It gives module initialization and teardown a small interface to create and remove `/sys/fs/orangefs`.

## Important APIs and Data Structures
The only declarations are `orangefs_sysfs_init()` and `orangefs_sysfs_exit()`.

## Control Flow
The header has no executable flow. Callers are expected to call `orangefs_sysfs_init()` during module load after prerequisite globals are initialized, and `orangefs_sysfs_exit()` during unload or initialization failure cleanup.

## Dependencies
The implementations live in `orangefs-sysfs.c` and depend on kobjects, sysfs, OrangeFS globals, daemon service operations, and statistics.

## Integration Points
`orangefs-mod.c` includes this header and uses it to manage sysfs lifecycle. The created sysfs files expose and modify state used by `file.c`, `inode.c`, `dcache.c`, the buffer-map slot allocator, and the userspace daemon.

## Risks
The header does not encode initialization ordering, so callers must ensure operation caches and shared globals exist before sysfs files can issue daemon-backed service operations.

## Test and Build Signals
Build validation is successful linkage between `orangefs-mod.o` and `orangefs-sysfs.o`. Runtime signals are `/sys/fs/orangefs` creation on module load and complete removal on module unload or init failure.
