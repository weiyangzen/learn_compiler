# Research: sources/linux/arch/xtensa/boot/Makefile

## Purpose
Controls Xtensa boot artifact generation, including compressed images, loader formats, and device-tree packaging.

## Important APIs/Data Structures
- Build variables and targets defined here include `KBUILD_CFLAGS	+= -fno-builtin`; `subdir-y	:= lib`; `targets		+= vmlinux.bin vmlinux.bin.gz`; `targets		+= uImage xipImage`; `boot-$(CONFIG_XTENSA_PLATFORM_ISS)    += Image`; `boot-$(CONFIG_XTENSA_PLATFORM_XT2000) += Image zImage uImage`; `boot-$(CONFIG_XTENSA_PLATFORM_XTFPGA) += Image zImage uImage`; `OBJCOPYFLAGS = --strip-all -R .comment -R .notes -O binary`.

## Control Flow
- Control flow is build-system driven rather than runtime-driven; make/Kbuild evaluates the assignments and targets in file order to decide artifacts and sub-build participation.

## Dependencies
- Compile-time dependencies are gated by configuration symbols including `CONFIG_XTENSA_PLATFORM_ISS`, `CONFIG_XTENSA_PLATFORM_XT2000`, `CONFIG_XTENSA_PLATFORM_XTFPGA`, `CONFIG_KERNEL_LOAD_ADDRESS`.
- The build behavior also depends on surrounding make variables and targets such as `KBUILD_CFLAGS	+= -fno-builtin`; `subdir-y	:= lib`; `targets		+= vmlinux.bin vmlinux.bin.gz`; `targets		+= uImage xipImage`; `boot-$(CONFIG_XTENSA_PLATFORM_ISS)    += Image`; `boot-$(CONFIG_XTENSA_PLATFORM_XT2000) += Image zImage uImage`.

## Integration Points
- Its primary integration point is the Linux build/config pipeline: the statements here determine which objects, headers, defaults, or binary artifacts become part of the architecture build.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- The file is consumed directly by Kbuild/Kconfig; representative statements include `KBUILD_CFLAGS	+= -fno-builtin`; `subdir-y	:= lib`; `targets		+= vmlinux.bin vmlinux.bin.gz`; `targets		+= uImage xipImage`.
- Configuration sensitivity is visible through `CONFIG_XTENSA_PLATFORM_ISS`, `CONFIG_XTENSA_PLATFORM_XT2000`, `CONFIG_XTENSA_PLATFORM_XTFPGA`, `CONFIG_KERNEL_LOAD_ADDRESS`.
