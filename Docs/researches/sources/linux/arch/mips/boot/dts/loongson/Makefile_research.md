# Research: sources/linux/arch/mips/boot/dts/loongson/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64_2core_2k1000.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_4core_ls7a.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_4core_rs780e.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_8core_rs780e.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64g_4core_ls7a.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64v_4core_virtio.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = cq-t300b.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = ls1b-demo.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = lsgz_1b_dev.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = smartloong-1c.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64_2core_2k1000.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_4core_ls7a.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_4core_rs780e.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64c_8core_rs780e.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64g_4core_ls7a.dtb`, `dtb-$(CONFIG_MACH_LOONGSON64) = loongson64v_4core_virtio.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = cq-t300b.dtb`, `dtb-$(CONFIG_MACH_LOONGSON32) = ls1b-demo.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
