# Research: sources/linux/arch/mips/sgi-ip32/ip32-memory.c

## Purpose
Reads CRIME memory-bank state and adds IP32 RAM banks to memblock. The implementation is organized around entry points like `prom_meminit`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `prom_meminit`.

## Control Flow
Early boot reaches this file before most drivers are alive; it reads controller state, turns hardware bank descriptions into `memblock` ranges, and then hands off to the generic MM code.

## Dependencies
Direct dependencies include `linux/types.h`, `linux/init.h`, `linux/kernel.h`, `linux/memblock.h`, `linux/mm.h`, `asm/ip32/crime.h`, `asm/bootinfo.h`, `asm/page.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Memory discovery bugs are high impact because a wrong bank map or reservation can corrupt RAM long before the root cause is obvious.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/types.h`, `linux/init.h`, `linux/kernel.h`, `linux/memblock.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
