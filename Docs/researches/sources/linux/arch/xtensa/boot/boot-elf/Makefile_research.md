# Research: sources/linux/arch/xtensa/boot/boot-elf/Makefile

## Purpose
Builds the ELF boot wrapper used for Xtensa loader environments that expect an ELF image.

## Important APIs/Data Structures
- Build variables and targets defined here include `OBJCOPY_ARGS := -O $(if $(CONFIG_CPU_BIG_ENDIAN),elf32-xtensa-be,elf32-xtensa-le)`; `CPPFLAGS_boot.lds += -P -C`; `KBUILD_AFLAGS += -mtext-section-literals`; `boot-y		:= bootstrap.o`; `targets		+= $(boot-y) boot.lds`; `OBJS		:= $(addprefix $(obj)/,$(boot-y))`; `--build-id=none \`.

## Control Flow
- Control flow is build-system driven rather than runtime-driven; make/Kbuild evaluates the assignments and targets in file order to decide artifacts and sub-build participation.

## Dependencies
- Compile-time dependencies are gated by configuration symbols including `CONFIG_CPU_BIG_ENDIAN`.
- The build behavior also depends on surrounding make variables and targets such as `OBJCOPY_ARGS := -O $(if $(CONFIG_CPU_BIG_ENDIAN),elf32-xtensa-be,elf32-xtensa-le)`; `CPPFLAGS_boot.lds += -P -C`; `KBUILD_AFLAGS += -mtext-section-literals`; `boot-y		:= bootstrap.o`; `targets		+= $(boot-y) boot.lds`; `OBJS		:= $(addprefix $(obj)/,$(boot-y))`.

## Integration Points
- Its primary integration point is the Linux build/config pipeline: the statements here determine which objects, headers, defaults, or binary artifacts become part of the architecture build.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- The file is consumed directly by Kbuild/Kconfig; representative statements include `OBJCOPY_ARGS := -O $(if $(CONFIG_CPU_BIG_ENDIAN),elf32-xtensa-be,elf32-xtensa-le)`; `CPPFLAGS_boot.lds += -P -C`; `KBUILD_AFLAGS += -mtext-section-literals`; `boot-y		:= bootstrap.o`.
- Configuration sensitivity is visible through `CONFIG_CPU_BIG_ENDIAN`.
