# Research: sources/linux/arch/arc/boot/Makefile

## Purpose
Defines ARC boot-image packaging rules that convert `vmlinux` into raw and wrapped boot artifacts.

## Important APIs/Data Structures
- `OBJCOPYFLAGS= -O binary -R .note -R .note.gnu.build-id -R .comment -S`: build-system assignment that contributes to object selection, flags, or target generation.
- `LINUX_START_TEXT = $$($(READELF) -h vmlinux | \`: build-system assignment that contributes to object selection, flags, or target generation.
- `UIMAGE_LOADADDR    = $(CONFIG_LINUX_LINK_BASE)`: build-system assignment that contributes to object selection, flags, or target generation.
- `UIMAGE_ENTRYADDR   = $(LINUX_START_TEXT)`: build-system assignment that contributes to object selection, flags, or target generation.

## Control Flow
The file first sets `OBJCOPYFLAGS`, derives the entry address from `readelf`, then defines `vmlinux.bin`, compressed binaries, and `uImage.*` targets. Each target delegates its work to standard Kbuild helpers such as `objcopy`, `gzip`, `lzma`, or `uimage`.

## Dependencies
- Configuration coupling: `CONFIG_LINUX_LINK_BASE`.
- Build-system dependencies are expressed directly through Kbuild variables such as `OBJCOPYFLAGS= -O binary -R .note -R .note.gnu.build-id -R .comment -S`, `LINUX_START_TEXT = $$($(READELF) -h vmlinux | \`, `UIMAGE_LOADADDR    = $(CONFIG_LINUX_LINK_BASE)`, and `UIMAGE_ENTRYADDR   = $(LINUX_START_TEXT)`.

## Integration Points
This file is reached through the `uImage` targets in `arch/arc/Makefile` and assumes host-side image tooling compatible with ARC, as noted in the comments.

## Risks
- Build metadata errors can exclude required objects or apply wrong flags without any source-level compiler error pointing at the real cause.
- Configuration-conditioned assignments make regressions easy to miss unless the affected build combinations are exercised explicitly.

## Test/Build Signals
- Build manifest data is explicit in assignments such as `OBJCOPYFLAGS= -O binary -R .note -R .note.gnu.build-id -R .comment -S`, `LINUX_START_TEXT = $$($(READELF) -h vmlinux | \`, `UIMAGE_LOADADDR    = $(CONFIG_LINUX_LINK_BASE)`, and `UIMAGE_ENTRYADDR   = $(LINUX_START_TEXT)`.
- Compile-time variability is visible through `CONFIG_LINUX_LINK_BASE`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
