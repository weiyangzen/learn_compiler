# Research: sources/linux/include/linux/elfnote-lto.h

## Purpose
Emits a Linux ELF note indicating whether the kernel image was built with link-time optimization.

## Important APIs/Data Structures
Defines note type `LINUX_ELFNOTE_LTO_INFO` and macro `BUILD_LTO_INFO`, which expands to `ELFNOTE32("Linux", LINUX_ELFNOTE_LTO_INFO, 1)` when `CONFIG_LTO` is enabled and `0` otherwise.

## Control Flow
Code including this header emits a static ELF note into a `.note.Linux` section at build time. No runtime flow exists.

## Dependencies
Includes `linux/elfnote.h` and depends on `CONFIG_LTO`.

## Integration Points
Integrates kernel build metadata with tools that inspect ELF PT_NOTE sections.

## Risks
The note is only useful if included in linked objects and retained through final linking. Consumers must interpret the descriptor as a boolean build signal.

## Test/Build Signals
Signals include `readelf -n`/ELF note inspection on LTO and non-LTO builds and build coverage of both `CONFIG_LTO` branches.
