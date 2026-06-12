# Research: sources/linux/fs/jffs2/Makefile

## Purpose
This Makefile declares how the JFFS2 filesystem module or built-in object is assembled. It lists the mandatory JFFS2 implementation objects and conditionally adds feature-specific objects based on Kconfig symbols.

## Important APIs and Data Structures
The main build target is `obj-$(CONFIG_JFFS2_FS) += jffs2.o`. The composite object lists core files in `jffs2-y`, including compression dispatch, directory/file/ioctl handling, node lists, allocation, reading, node management, scanning, garbage collection, symlink/build/erase/background/fs/writev/super/debug code. Conditional fragments include write buffering, xattr handlers, security labels, POSIX ACLs, compressors, and summaries.

## Control Flow
When `CONFIG_JFFS2_FS` is enabled, Kbuild links all `jffs2-y` members into `jffs2.o`. Additional `jffs2-$(CONFIG_...)` assignments append optional objects only for enabled features. The resulting composite is then linked built-in or as a module depending on the tristate value of `CONFIG_JFFS2_FS`.

## Dependencies
The file depends directly on Kconfig symbols from `sources/linux/fs/jffs2/Kconfig` and on Kbuild composite-object semantics. Optional object inclusion also depends on the corresponding source files and their external library dependencies, such as zlib or LZO when selected.

## Integration Points
This file connects JFFS2 configuration to compilation. Source files such as `acl.c`, `background.c`, and `build.c` become part of `jffs2.o` through this object list. Build-system changes here affect which filesystem features are present at runtime and which symbols must resolve during link.

## Risks
Omitting a required core object would produce missing symbols or a filesystem that mounts but lacks essential behavior. Adding feature objects without matching Kconfig dependencies can cause unresolved references to optional subsystems. The conditional object list must stay aligned with Kconfig defaults and source-level `#ifdef` stubs.

## Test and Build Signals
Build signals include `jffs2.o` being generated when `CONFIG_JFFS2_FS` is enabled and optional objects appearing in build logs for the selected features. A configuration with ACL, xattr, summary, and compressors enabled should link all corresponding objects without unresolved symbols. Minimal builds should omit optional objects while still linking the mandatory filesystem.
