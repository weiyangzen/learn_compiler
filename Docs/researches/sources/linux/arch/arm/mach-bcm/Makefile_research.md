# Research: sources/linux/arch/arm/mach-bcm/Makefile

## Purpose
- Controls which ARM library or machine-support objects are compiled into this directory based on `CONFIG_*` settings.

## Important APIs/Data Structures
- Important build mappings include obj-$(CONFIG_ARCH_BCM_CYGNUS) +=  bcm_cygnus.o; obj-$(CONFIG_ARCH_BCM_HR2)	+= bcm_hr2.o; obj-$(CONFIG_ARCH_BCM_NSP)	+= bcm_nsp.o; obj-$(CONFIG_SMP)		+= platsmp.o; obj-$(CONFIG_ARCH_BCM_281XX)	+= board_bcm281xx.o; obj-$(CONFIG_ARCH_BCM_21664)	+= board_bcm21664.o; obj-$(CONFIG_ARCH_BCM_23550)	+= board_bcm23550.o; obj-$(CONFIG_ARCH_BCM_MOBILE_SMP) += platsmp.o; obj-$(CONFIG_ARCH_BCM_MOBILE_L2_CACHE) += kona_l2_cache.o; obj-$(CONFIG_ARCH_BCM_MOBILE_SMC) += bcm_kona_smc.o.

## Control Flow
- The kernel build reads these variable assignments during directory traversal and adds the selected objects to `built-in.a` or the local object list.

## Dependencies
- Object selection is conditional on symbols such as CONFIG_ARCH_BCM_CYGNUS, CONFIG_ARCH_BCM_HR2, CONFIG_ARCH_BCM_NSP, CONFIG_SMP, CONFIG_ARCH_BCM_281XX, CONFIG_ARCH_BCM_21664, CONFIG_ARCH_BCM_23550, CONFIG_ARCH_BCM_MOBILE_SMP, CONFIG_ARCH_BCM_MOBILE_L2_CACHE, CONFIG_ARCH_BCM_MOBILE_SMC.

## Integration Points
- This file is the integration point between architecture Kconfig choices and the actual low-level code linked into the ARM kernel image.

## Risks
- A wrong object list, missing generated-header dependency, or mis-scoped `CONFIG_*` guard changes the linked ABI even though the source files themselves stay untouched.

## Test/Build Signals
- Build signals are the `obj-*` and `lib-*` lines, plus any explicit generated-header prerequisites or compiler-flag overrides declared here.
