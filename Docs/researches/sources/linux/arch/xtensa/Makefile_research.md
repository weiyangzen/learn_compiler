# Research: sources/linux/arch/xtensa/Makefile

## Purpose
Defines Xtensa architecture build flags, image targets, platform include paths, and subdirectory participation for the kernel build.

## Important APIs/Data Structures
- Build variables and targets defined here include `variant-y := $(CONFIG_XTENSA_VARIANT_NAME)`; `VARIANT = $(variant-y)`; `CROSS_COMPILE = xtensa_$(VARIANT)-`; `platform-$(CONFIG_XTENSA_PLATFORM_XT2000)	:= xt2000`; `platform-$(CONFIG_XTENSA_PLATFORM_ISS)		:= iss`; `platform-$(CONFIG_XTENSA_PLATFORM_XTFPGA)	:= xtfpga`; `KBUILD_CFLAGS += -ffreestanding -D__linux__`; `KBUILD_CFLAGS += -pipe -mlongcalls -mtext-section-literals`.

## Control Flow
- Control flow is label-driven in assembly, with notable handoff points such as `archheaders`.

## Dependencies
- Compile-time dependencies are gated by configuration symbols including `CONFIG_XTENSA_VARIANT_NAME`, `CONFIG_XTENSA_PLATFORM_XT2000`, `CONFIG_XTENSA_PLATFORM_ISS`, `CONFIG_XTENSA_PLATFORM_XTFPGA`, `CONFIG_KERNEL_ABI_CALL0`, `CONFIG_LD_NO_RELAX`, `CONFIG_CPU_BIG_ENDIAN`.
- The build behavior also depends on surrounding make variables and targets such as `variant-y := $(CONFIG_XTENSA_VARIANT_NAME)`; `VARIANT = $(variant-y)`; `CROSS_COMPILE = xtensa_$(VARIANT)-`; `platform-$(CONFIG_XTENSA_PLATFORM_XT2000)	:= xt2000`; `platform-$(CONFIG_XTENSA_PLATFORM_ISS)		:= iss`; `platform-$(CONFIG_XTENSA_PLATFORM_XTFPGA)	:= xtfpga`.

## Integration Points
- Its primary integration point is the Linux build/config pipeline: the statements here determine which objects, headers, defaults, or binary artifacts become part of the architecture build.
- Concrete entry points or labels in this file form the runtime handoff surface for neighboring architecture code.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- The file is consumed directly by Kbuild/Kconfig; representative statements include `variant-y := $(CONFIG_XTENSA_VARIANT_NAME)`; `VARIANT = $(variant-y)`; `CROSS_COMPILE = xtensa_$(VARIANT)-`; `platform-$(CONFIG_XTENSA_PLATFORM_XT2000)	:= xt2000`.
- Configuration sensitivity is visible through `CONFIG_XTENSA_VARIANT_NAME`, `CONFIG_XTENSA_PLATFORM_XT2000`, `CONFIG_XTENSA_PLATFORM_ISS`, `CONFIG_XTENSA_PLATFORM_XTFPGA`, `CONFIG_KERNEL_ABI_CALL0`, `CONFIG_LD_NO_RELAX`.
