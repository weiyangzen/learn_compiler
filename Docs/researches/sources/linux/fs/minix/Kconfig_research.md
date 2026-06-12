# Research: sources/linux/fs/minix/Kconfig

## Purpose
`Kconfig` declares build-time configuration options for MINIX filesystem support. It controls whether the MINIX filesystem is built, whether it may be modular, and which endian/indexing compatibility helpers are selected for certain architectures.

## Important APIs and Data Structures
The main configuration symbol is `CONFIG_MINIX_FS`, a tristate option labeled "Minix file system support". It depends on `BLOCK` and selects `BUFFER_HEAD`. It can be built into the kernel or as the `minix` module.

Derived boolean symbols are `CONFIG_MINIX_FS_NATIVE_ENDIAN` and `CONFIG_MINIX_FS_BIG_ENDIAN_16BIT_INDEXED`. Both default to `MINIX_FS` when their architecture dependency is met.

## Control Flow
There is no runtime control flow. During configuration, selecting `MINIX_FS` enables compilation of the minix objects listed in the Makefile. Architecture-specific dependencies select endian/indexing behavior: native-endian support is enabled for MicroBlaze, MIPS, S390, SuperH, SPARC, Xtensa, and non-MMU M68K; big-endian 16-bit indexed behavior is enabled for MMU M68K.

## Dependencies
The file depends on the kernel Kconfig system and symbols such as `BLOCK`, architecture symbols, `MMU`, and `BUFFER_HEAD`. It pairs with `sources/linux/fs/minix/Makefile`, which consumes `CONFIG_MINIX_FS`.

## Integration Points
The Kconfig help text describes the user-facing option and module name. The selected `BUFFER_HEAD` dependency is essential because MINIX code in `bitmap.c`, `dir.c`, and `file.c` uses buffer-head based block and metadata operations. Endian-related config symbols are consumed by MINIX headers/implementation outside this file.

## Risks
Wrong dependencies can expose MINIX builds without required block or buffer-head APIs. Architecture-specific endian options are narrow and can silently affect on-disk compatibility if expanded incorrectly. Since root filesystems cannot depend on modules early in boot, the help warns that root MINIX support must be built-in.

## Test and Build Signals
Build signals are Kconfig accepting `CONFIG_MINIX_FS=y`, `m`, and `n`; `select BUFFER_HEAD` appearing in generated config; and architecture-specific derived symbols matching the target architecture. Module builds should produce `minix.ko`; built-in builds should link minix objects into the kernel filesystem set.
