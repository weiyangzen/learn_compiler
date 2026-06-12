# Research: sources/linux/arch/mips/sibyte/bcm1480/setup.c

## Purpose
Performs early platform setup such as memory, I/O window, reboot hooks, and generic machine glue. The implementation is organized around entry points like `setup_bcm1x80_bcm1x55`, `sys_rev_decode`, `bcm1480_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `setup_bcm1x80_bcm1x55`, `sys_rev_decode`, `bcm1480_setup`. exported symbols include `soc_type`, `periph_rev`, `zbbus_mhz`.

## Control Flow
The main path runs very early: firmware data is parsed, platform globals are initialized, and generic MIPS hooks are populated before later initcalls depend on them.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/export.h`, `linux/reboot.h`, `linux/string.h`, `asm/bootinfo.h`, `asm/cpu.h`, `asm/mipsregs.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `soc_type`, `periph_rev`, `zbbus_mhz`.

## Risks
These early-boot paths execute before most debugging facilities exist, so small mistakes can stop the machine before later subsystems initialize. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/export.h`, `linux/reboot.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
