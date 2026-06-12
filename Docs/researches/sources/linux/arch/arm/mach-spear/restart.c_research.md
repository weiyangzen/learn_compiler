# Research: sources/linux/arch/arm/mach-spear/restart.c

## Purpose
This file implements platform restart for SPEAr SoCs. It selects either a software restart back to ROM or a hardware reset path based on reboot mode and active architecture family.

## Important APIs/Data Structures
The only exported API is `spear_restart(enum reboot_mode mode, const char *cmd)`. It uses `SPEAR13XX_SYS_SW_RES` for SPEAr13xx hardware reset and `sysctl_soft_reset()` against `VA_SPEAR_SYS_CTRL_BASE` for SPEAr3xx/6xx hardware reset.

## Control Flow
If the reboot mode is `REBOOT_SOFT`, the function jumps to address 0 with `soft_restart(0)`. Otherwise it performs a hardware reset using the family-specific MMIO mechanism guarded by build-time `CONFIG_ARCH_*` checks.

## Dependencies
It depends on `spear.h` for virtual base addresses, generic ARM restart helpers, and the architecture-family Kconfig split to choose the correct hardware reset method. The file is referenced by multiple DT machine descriptors.

## Integration Points
This is the restart callback used by SPEAr machine descriptors in the subset. It is the common reset implementation across several SoC-specific setup files.

## Risks
Reset behavior is family-specific and controlled by compile-time guards, so misconfiguration can select the wrong reset mechanism. The soft-restart path also assumes address 0 contains valid ROM/boot code.

## Test/Build Signals
Build signals are successful linkage with reboot and SP810/system-control helpers. Runtime validation is correct warm reboot behavior for both software and hardware restart requests.
