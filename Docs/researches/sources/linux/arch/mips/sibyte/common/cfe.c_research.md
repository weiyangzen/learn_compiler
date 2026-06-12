# Research: sources/linux/arch/mips/sibyte/common/cfe.c

## Purpose
Bridges CFE firmware services into Linux boot, memory discovery, console, and reboot handling. The implementation is organized around entry points like `cfe_linux_exit`, `cfe_linux_restart`, `cfe_linux_halt`, `prom_meminit`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `cfe_linux_exit`, `cfe_linux_restart`, `cfe_linux_halt`, `prom_meminit`, `initrd_setup`, `prom_init`, `prom_putchar`. notable register or flag macros include `MAX_RAM_SIZE`.

## Control Flow
Generic MIPS hook functions present here include `prom_init`. The main path runs very early: firmware data is parsed, platform globals are initialized, and generic MIPS hooks are populated before later initcalls depend on them.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/linkage.h`, `linux/mm.h`, `linux/memblock.h`, `linux/pm.h`, `linux/smp.h`, `asm/bootinfo.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `prom_init`, `prom_putchar`.

## Risks
These early-boot paths execute before most debugging facilities exist, so small mistakes can stop the machine before later subsystems initialize.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/linkage.h`, `linux/mm.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
