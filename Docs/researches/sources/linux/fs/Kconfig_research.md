# Research: sources/linux/fs/Kconfig

## Purpose
Top-level filesystem Kconfig menu that wires core filesystem features and filesystem family submenus together.

## Important APIs/data structures
Defines core symbols such as `DCACHE_WORD_ACCESS`, `VALIDATE_FS_PARSER`, `FS_IOMAP`, `FS_STACK`, `BUFFER_HEAD`, `LEGACY_DIRECT_IO`, `FS_DAX`, `FS_POSIX_ACL`, `EXPORTFS`, and `FILE_LOCKING`, then sources many filesystem-specific Kconfig files including `fs/adfs/Kconfig` and network filesystem menus.

## Control flow
Kconfig presents the `File systems` menu, gates block filesystems behind `if BLOCK`, defines cache/pseudo/misc/network submenus, and uses `source` statements to include per-filesystem configuration files. Some symbols select helper subsystems such as iomap, DAX, POSIX ACL, and file locking.

## Dependencies
Depends on global Kconfig symbols such as `BLOCK`, `MMU`, `ZONE_DEVICE`, `NET`, `SHMEM`, architecture capability symbols, and many sourced filesystem Kconfigs.

## Integration points
This file is the integration point that makes ADFS, 9P/network filesystems, binfmt, pseudo filesystems, and core fs helper options visible to kernel configuration.

## Risks
Ordering and dependency mistakes can hide filesystem options, allow invalid helper combinations, or alter default kernel behavior. Menu guards such as `MISC_FILESYSTEMS` and `NETWORK_FILESYSTEMS` determine whether entire source trees are configurable.

## Test/build signals
Signals are Kconfig parse success, expected menu visibility, and downstream Makefile object selection through the symbols defined or sourced here.
