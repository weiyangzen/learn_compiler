# Research: sources/linux/arch/arm/mach-spear/Kconfig

## Purpose
This Kconfig file defines the ST SPEAr ARM platform family and its subfamilies. It exposes configuration entries for SPEAr13xx, SPEAr3xx, and SPEAr6xx support plus DT-based machine selections for specific SoCs.

## Important APIs/Data Structures
Important symbols include `PLAT_SPEAR`, `ARCH_SPEAR13XX`, `MACH_SPEAR1310`, `MACH_SPEAR1340`, `ARCH_SPEAR3XX`, `MACH_SPEAR300`, `MACH_SPEAR310`, `MACH_SPEAR320`, `ARCH_SPEAR6XX`, and `ARCH_SPEAR_AUTO`. The file also selects family-specific generic services like GIC, VIC, SCU, TWD, pinctrl, and AMBA support.

## Control Flow
Kconfig resolution determines which family and machine objects are eligible for compilation. `ARCH_SPEAR_AUTO` adds a small piece of policy by auto-selecting `ARCH_SPEAR3XX` when neither SPEAr13xx nor SPEAr6xx is active.

## Dependencies
It depends on the ARM multi-platform split between v7 and v5 as well as endianness constraints for the older families. It also depends on the selected generic subsystems existing and matching the assumptions in the directory’s C and assembly code.

## Integration Points
This file feeds directly into `mach-spear/Makefile`, which chooses family-common code, SMP support, and per-machine setup objects. Runtime code across the directory assumes the relevant interrupt controller, timer, and pinctrl infrastructure selected here.

## Risks
Mis-specified dependency or select logic can cross-wire v5/v7 family code or hide the wrong machine options. The family split is especially important because some files are only valid on SPEAr13xx SMP-capable ARMv7 hardware.

## Test/Build Signals
Build signals include correct menu visibility and successful object selection for each family. Runtime validation is indirect but includes the availability of the expected interrupt, SMP, and device-tree support.
