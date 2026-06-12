# Research: sources/linux/arch/mips/sgi-ip32/crime.c

## Purpose
Initializes the IP32 CRIME/MACE blocks and handles CRIME memory/CPU error interrupts. The implementation is organized around entry points like `crime_init`, `crime_memerr_intr`, `crime_cpuerr_intr`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `crime_init`, `crime_memerr_intr`, `crime_cpuerr_intr`. important local structures include `sgi_crime`, `sgi_mace`. exported symbols include `mace`.

## Control Flow
Early boot reaches this file before most drivers are alive; it reads controller state, turns hardware bank descriptions into `memblock` ranges, and then hands off to the generic MM code.

## Dependencies
Direct dependencies include `linux/types.h`, `linux/init.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/export.h`, `asm/bootinfo.h`, `asm/io.h`, `asm/mipsregs.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `mace`.

## Risks
Memory discovery bugs are high impact because a wrong bank map or reservation can corrupt RAM long before the root cause is obvious. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/types.h`, `linux/init.h`, `linux/kernel.h`, `linux/interrupt.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
