# Research: sources/linux/fs/nilfs2/Kconfig

## Purpose
`Kconfig` exposes the `NILFS2_FS` kernel configuration option. It documents NILFS2 as a log-structured filesystem with continuous checkpointing and mountable read-only snapshots, and it declares the core feature dependencies selected when NILFS2 support is built.

## Important APIs/Data Structures
- `config NILFS2_FS` defines a tristate option named "NILFS2 file system support".
- `select BUFFER_HEAD`, `select CRC32`, and `select LEGACY_DIRECT_IO` pull in required infrastructure.
- The help text states the module name is `nilfs2` when built as a module and notes unsupported features: atime, extended attributes, and POSIX ACLs.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting `NILFS2_FS=y` builds NILFS2 into the kernel, `NILFS2_FS=m` builds it as a module, and `NILFS2_FS=n` excludes the Makefile object list.

## Dependencies
The option depends indirectly on kernel filesystem configuration mechanics and selects buffer-head support, CRC32 support, and legacy direct I/O support. The file itself does not reference source-level symbols.

## Integration Points
- `sources/linux/fs/nilfs2/Makefile` uses `obj-$(CONFIG_NILFS2_FS) += nilfs2.o` to bind this option to compilation.
- NILFS2 source files such as `alloc.c` and `bmap.c` are included in the `nilfs2-y` object list only when this option is enabled.
- The help text sets user-facing expectations for filesystem feature support.

## Risks
- Missing a required `select` can cause build failures or runtime feature gaps in NILFS2.
- The help text can become stale if NILFS2 feature support changes elsewhere.
- Since this is a tristate filesystem option, module-only issues can be missed by built-in-only build testing.

## Test/Build Signals
- Build matrix should include `CONFIG_NILFS2_FS=y`, `CONFIG_NILFS2_FS=m`, and `CONFIG_NILFS2_FS=n`.
- A module build should produce a `nilfs2` module.
- Configuration tests should confirm selected dependencies are available when NILFS2 is enabled.
