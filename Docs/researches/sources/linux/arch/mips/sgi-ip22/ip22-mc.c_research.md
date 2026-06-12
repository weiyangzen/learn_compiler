# Research: sources/linux/arch/mips/sgi-ip22/ip22-mc.c

## Purpose
Initializes the SGI memory controller and probes available memory banks. The implementation is organized around entry points like `get_bank_addr`, `get_bank_size`, `get_bank_config`, `probe_memory`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `get_bank_addr`, `get_bank_size`, `get_bank_config`, `probe_memory`, `sgimc_init`, `prom_cleanup`. important local structures include `sgimc_regs`. exported symbols include `sgimc`.

## Control Flow
Early boot reaches this file before most drivers are alive; it reads controller state, turns hardware bank descriptions into `memblock` ranges, and then hands off to the generic MM code.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/export.h`, `linux/kernel.h`, `linux/memblock.h`, `linux/spinlock.h`, `asm/io.h`, `asm/bootinfo.h`, `asm/sgialib.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `sgimc`.

## Risks
Memory discovery bugs are high impact because a wrong bank map or reservation can corrupt RAM long before the root cause is obvious. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/export.h`, `linux/kernel.h`, `linux/memblock.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
