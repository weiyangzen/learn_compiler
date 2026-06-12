# Research: sources/linux/arch/arc/Makefile

## Purpose
Translates ARC configuration choices into compiler flags, linker flags, library selection, platform directory inclusion, and boot-image build rules.

## Important APIs/Data Structures
- `KBUILD_DEFCONFIG := haps_hs_smp_defconfig`: build-system assignment that contributes to object selection, flags, or target generation.
- `CROSS_COMPILE := $(call cc-cross-prefix, arc-linux- arceb-linux- arc-linux-gnu-)`: build-system assignment that contributes to object selection, flags, or target generation.
- `cflags-y	+= -fno-common -pipe -fno-builtin -mmedium-calls -mswape -D__linux__`: build-system assignment that contributes to object selection, flags, or target generation.
- `tune-mcpu-def-$(CONFIG_ISA_ARCOMPACT)	:= -mcpu=arc700`: build-system assignment that contributes to object selection, flags, or target generation.

## Control Flow
Most of the behavior is expressed through conditional variable assignments. The file computes a default `CROSS_COMPILE`, chooses `-mcpu` flags from ISA/config, adds feature flags such as `-mlock` or endian options, exposes `LIBGCC`, registers platform `core-*` directories, and defines `uImage` convenience targets that recurse into `arch/arc/boot`.

## Dependencies
- Configuration coupling: `CONFIG_ISA_ARCOMPACT`, `CONFIG_ISA_ARCV2`, `CONFIG_ARC_TUNE_MCPU`, `CONFIG_ARC_CURR_IN_REG`, `CONFIG_ARC_HAS_LLSC`, and `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`.
- Build-system dependencies are expressed directly through Kbuild variables such as `KBUILD_DEFCONFIG := haps_hs_smp_defconfig`, `CROSS_COMPILE := $(call cc-cross-prefix, arc-linux- arceb-linux- arc-linux-gnu-)`, `cflags-y	+= -fno-common -pipe -fno-builtin -mmedium-calls -mswape -D__linux__`, and `tune-mcpu-def-$(CONFIG_ISA_ARCOMPACT)	:= -mcpu=arc700`.

## Integration Points
It is the central bridge between ARC `CONFIG_*` selections and the generic kernel build system, making sure all ARC objects share consistent ISA and ABI settings.

## Risks
- Build metadata errors can exclude required objects or apply wrong flags without any source-level compiler error pointing at the real cause.
- Configuration-conditioned assignments make regressions easy to miss unless the affected build combinations are exercised explicitly.

## Test/Build Signals
- Build manifest data is explicit in assignments such as `KBUILD_DEFCONFIG := haps_hs_smp_defconfig`, `CROSS_COMPILE := $(call cc-cross-prefix, arc-linux- arceb-linux- arc-linux-gnu-)`, `cflags-y	+= -fno-common -pipe -fno-builtin -mmedium-calls -mswape -D__linux__`, and `tune-mcpu-def-$(CONFIG_ISA_ARCOMPACT)	:= -mcpu=arc700`.
- Compile-time variability is visible through `CONFIG_ISA_ARCOMPACT`, `CONFIG_ISA_ARCV2`, `CONFIG_ARC_TUNE_MCPU`, `CONFIG_ARC_CURR_IN_REG`, and `CONFIG_ARC_HAS_LLSC`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
