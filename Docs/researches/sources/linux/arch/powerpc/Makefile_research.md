# Research: sources/linux/arch/powerpc/Makefile

## Purpose
This is the main PowerPC architecture Makefile. It chooses toolchain prefixes, sets ABI and endian flags, configures kernel and module code-generation policy, and defines how architecture-specific boot images are built.

## Important APIs / Data Structures
Important build variables include `BITS`, `UTS_MACHINE`, `KBUILD_CPPFLAGS`, `KBUILD_AFLAGS`, `KBUILD_CFLAGS`, `LDFLAGS_vmlinux`, `CC_FLAGS_FTRACE`, and the `BOOT_TARGETS*` groups. It also generates derived defconfigs such as `ppc64le_defconfig` and guest variants.

## Control Flow
The file first auto-detects cross prefixes if needed, then derives 32-bit versus 64-bit mode, endian mode, ABI flags, tracing flags, and code-model choices from configuration. Later sections route `make zImage`, `uImage`, and similar targets into `arch/powerpc/boot`, and finally expose generated defconfig targets.

## Dependencies
It depends on global Kbuild variables, compiler capability probes, linker capabilities, endianness and ABI Kconfig symbols, and the boot-wrapper build in `arch/powerpc/boot/Makefile`.

## Integration Points
This file is the central build bridge between top-level kernel make logic and the PowerPC architecture implementation. It feeds flags to all PowerPC code, coordinates module save/restore support with `crtsavres.o`, and invokes the boot-wrapper tree for image packaging.

## Risks
Toolchain-flag drift is the main risk. This file hard-codes nuanced assumptions about ELF ABI versions, pcrel/prefixed support, module code models, tracing instrumentation, and endian behavior; a small change can break only one architecture slice and be hard to notice.

## Test / Build Signals
Signals include correct `UTS_MACHINE` values, successful big-endian and little-endian builds, valid module linkage, and working boot image targets such as `zImage`, `uImage`, and board-specific image flavors.
