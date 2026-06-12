# Research: sources/linux/arch/m68k/Makefile

## Purpose
Supplies architecture-specific build flags, compression targets, toolchain defaults, and install rules for Linux/m68k.

## Important APIs/Data Structures
Defines `KBUILD_DEFCONFIG`, many `cpuflags-$(CONFIG_...)` mappings, `KBUILD_AFLAGS`, `KBUILD_CFLAGS`, `KBUILD_LDFLAGS`, `libs-y`, and image targets such as `zImage`, `vmlinux.gz`, and `vmlinux.bz2`.

## Control Flow
During build evaluation, the file chooses CPU compiler flags based on configuration, adjusts flags for MMU vs non-MMU, sets the ELF linker emulation, and defines compressed image rules and install helpers.

## Dependencies
Depends on the CPU and MMU symbols from the m68k Kconfig fragments and on generic kernel build macros like `cc-option`.

## Integration Points
This Makefile turns Kconfig CPU symbols into actual compiler code-generation flags, so it directly affects every source file in the subset. Non-MMU 68000 builds especially depend on `-m68000` and `uClinux` preprocessor defines set here.

## Risks
Incorrect CPU flags can generate unsupported instructions or silently pessimize code. Because some flags are conditionally omitted for compatibility, behavior depends on subtle symbol combinations. Compression/install rules are legacy and may bit-rot if not exercised.

## Test/Build Signals
Signals include correct compiler command lines, successful assembly/link of m68k targets, and production of `vmlinux.gz` or `vmlinux.bz2` images.
