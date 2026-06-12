# Research: sources/linux/usr/include/Makefile

## Purpose
Kbuild rules for generating and embedding the kernel initramfs image.

## Important APIs/data structures
Defines compression selection variables, `gen_init_cpio` host program, `initramfs_data.cpio`, dependency file generation, and `initramfs_inc_data` rules.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
If the initramfs source is a cpio archive it may be used directly; otherwise `gen_initramfs.sh` creates a cpio list/archive, compression is applied, and `initramfs_data.o` embeds it.

## Dependencies
Depends on Kconfig compression symbols, `gen_initramfs.sh`, `gen_init_cpio`, selected source files, and kbuild compression commands.

## Integration points
Connects `CONFIG_INITRAMFS_SOURCE` to the final kernel object containing initramfs payload data.

## Risks
Dependency tracking must catch added/removed files; double-compression avoidance depends on filename suffix recognition.

## Test/build signals
Build with `CONFIG_BLK_DEV_INITRD=y` and confirm `initramfs_data.cpio`, `initramfs_inc_data`, and `initramfs_data.o` are generated.
