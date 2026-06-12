# Research: sources/linux/arch/sh/Makefile

## Purpose
Defines the main SuperH architecture build rules, including ISA-specific compiler and assembler
flags, endianness-dependent linker behavior, image targets, include paths, and architecture-specific
subdirectory wiring.

## Important APIs/Data Structures
Important variables include `KBUILD_DEFCONFIG`, the `isa-*` and `cflags-*` families, `isaflags-y`,
`KBUILD_IMAGE`, `ld_bfd`, `machdir-*`, `cpuincdir-*`, `KBUILD_CPPFLAGS`, `KBUILD_CFLAGS`,
`KBUILD_AFLAGS`, and the `BOOT_TARGETS` list.

## Control Flow
The Makefile first chooses ISA and compiler flags from CPU feature symbols, then adds endianness-
specific compiler and linker flags, selects the default boot image, exports machine and CPU include
directories, and defines phony targets that defer final image construction to `arch/sh/boot`. It
also synthesizes toolchain fallbacks for restricted compilers and conditionally enables profiling or
unwind-table flags.

## Dependencies
Depends heavily on SH Kconfig symbols, on kernel top-level build macros such as `cc-option` and `as-
option`, and on subdirectories like `arch/sh/boot`, `arch/sh/tools`, and `arch/sh/kernel/syscalls`.
The file is where configuration results become concrete compiler and linker settings.

## Integration Points
Integration is broad: every SH object build goes through the flags assembled here, and board or CPU
include directories are exported globally from this file. The archhelp text also defines the user-
facing image targets for SH builds.

## Risks
Main risks are toolchain compatibility and configuration-to-flag mismatches. The file tries hard to
handle odd multilib toolchains, but a wrong ISA or endian flag here would corrupt every compiled
object or make the final link fail in opaque ways.

## Test/Build Signals
Build signals are explicit: successful `archprepare`, generated image targets, and correct selection
of `zImage`, `uImage`, or `vmlinux` outputs. There are no runtime tests here; the Makefile itself is
the build-control surface.
