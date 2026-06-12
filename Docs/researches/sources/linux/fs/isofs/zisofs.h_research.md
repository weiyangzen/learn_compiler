# Research: sources/linux/fs/isofs/zisofs.h

## Purpose
This header declares the compressed isofs subsystem entry points when zisofs support is enabled.

## Important APIs and Data Structures
Under `CONFIG_ZISOFS`, it declares `zisofs_aops`, `zisofs_init`, and `zisofs_cleanup`. These are implemented in `compress.c`.

## Control Flow
There is no runtime flow in the header. Conditional compilation hides declarations when zisofs support is disabled.

## Dependencies
It depends on `CONFIG_ZISOFS` and the address-space operation type from VFS headers included before or through users such as `isofs.h`.

## Integration Points
`inode.c` includes this header to call `zisofs_init` and `zisofs_cleanup` at module load/unload and to assign `zisofs_aops` to compressed file inodes. `compress.c` includes it to match declarations.

## Risks
The header must remain consistent with Makefile/Kconfig gating. Declaring symbols only under `CONFIG_ZISOFS` prevents accidental references when `compress.o` is not built.

## Test and Build Signals
Build both with and without `CONFIG_ZISOFS`. With support enabled, mount and read a zisofs compressed image; without it, compressed files should not use `zisofs_aops`.
