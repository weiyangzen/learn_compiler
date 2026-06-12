# Research: sources/linux/arch/nios2/Makefile

## Purpose
Defines build composition for `sources/linux/arch/nios2/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `KBUILD_DEFCONFIG` = `3c120_defconfig`
- `UTS_SYSNAME` = `Linux`
- `LIBGCC` = `$(shell $(CC) $(KBUILD_CFLAGS) $(KCFLAGS) -print-libgcc-file-name)`
- `KBUILD_AFLAGS` = `-march=r$(CONFIG_NIOS2_ARCH_REVISION)`
- `KBUILD_CFLAGS` = `-pipe -D__linux__ -D__ELF__`
- `KBUILD_CFLAGS` = `-march=r$(CONFIG_NIOS2_ARCH_REVISION)`
- `KBUILD_CFLAGS` = `$(if $(CONFIG_NIOS2_HW_MUL_SUPPORT),-mhw-mul,-mno-hw-mul)`
- `KBUILD_CFLAGS` = `$(if $(CONFIG_NIOS2_HW_MULX_SUPPORT),-mhw-mulx,-mno-hw-mulx)`

## Control Flow
- Build flow is declarative rather than procedural: `KBUILD_DEFCONFIG` drives `3c120_defconfig`; `KBUILD_AFLAGS` drives `-march=r$(CONFIG_NIOS2_ARCH_REVISION)`; `KBUILD_CFLAGS` drives `-pipe -D__linux__ -D__ELF__`; `KBUILD_CFLAGS` drives `-march=r$(CONFIG_NIOS2_ARCH_REVISION)`; `KBUILD_CFLAGS` drives `$(if $(CONFIG_NIOS2_HW_MUL_SUPPORT),-mhw-mul,-mno-hw-mul)`.
- Visible rule edges: `KBUILD_DEFCONFIG` <- `= 3c120_defconfig`; `UTS_SYSNAME = Linux

export MMU

LIBGCC` <- `= $(shell $(CC) $(KBUILD_CFLAGS) $(KCFLAGS) -print-libgcc-file-name)`; `KBUILD_AFLAGS += -march=r$(CONFIG_NIOS2_ARCH_REVISION)

KBUILD_CFLAGS += -pipe -D__linux__ -D__ELF__
KBUILD_CFLAGS += -march=r$(CONFIG_NIOS2_ARCH_REVISION)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_HW_MUL_SUPPORT),-mhw-mul,-mno-hw-mul)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_HW_MULX_SUPPORT),-mhw-mulx,-mno-hw-mulx)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_HW_DIV_SUPPORT),-mhw-div,-mno-hw-div)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_BMX_SUPPORT),-mbmx,-mno-bmx)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_CDX_SUPPORT),-mcdx,-mno-cdx)
KBUILD_CFLAGS += $(if $(CONFIG_NIOS2_FPU_SUPPORT),-mcustom-fpu-cfg=60-1,)

KBUILD_CFLAGS += -fno-optimize-sibling-calls
KBUILD_CFLAGS += -DUTS_SYSNAME=\"$(UTS_SYSNAME)\"
KBUILD_CFLAGS += -fno-builtin
KBUILD_CFLAGS += -G 0

libs-y		+= arch/nios2/lib/ $(LIBGCC)

INSTALL_PATH ?= /tftpboot
nios2-boot` <- `= arch/$(ARCH)/boot`; `BOOT_TARGETS = vmImage zImage
PHONY += $(BOOT_TARGETS) install
KBUILD_IMAGE` <- `= $(nios2-boot)/vmImage`.

## Dependencies
- Build-time dependencies are gated by: `CONFIG_NIOS2_ARCH_REVISION`, `CONFIG_NIOS2_HW_MUL_SUPPORT`, `CONFIG_NIOS2_HW_MULX_SUPPORT`, `CONFIG_NIOS2_HW_DIV_SUPPORT`, `CONFIG_NIOS2_BMX_SUPPORT`, `CONFIG_NIOS2_CDX_SUPPORT`, `CONFIG_NIOS2_FPU_SUPPORT`.

## Integration Points
- Integration happens through Kbuild variable assignments in this file.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Build participation is explicit through `KBUILD_DEFCONFIG`, `KBUILD_AFLAGS`, `KBUILD_CFLAGS`, `KBUILD_IMAGE`.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
