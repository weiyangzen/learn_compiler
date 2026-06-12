# Research: sources/linux/arch/mips/rb532/setup.c

## Purpose
Performs early platform setup such as memory, I/O window, reboot hooks, and generic machine glue. The implementation is organized around entry points like `rb_machine_restart`, `rb_machine_halt`, `plat_mem_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `rb_machine_restart`, `rb_machine_halt`, `plat_mem_setup`. important local structures include `pci_reg`, `resource`. exported symbols include `pci_reg`.

## Control Flow
Generic MIPS hook functions present here include `plat_mem_setup`. The main path runs very early: firmware data is parsed, platform globals are initialized, and generic MIPS hooks are populated before later initcalls depend on them.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/export.h`, `asm/bootinfo.h`, `asm/reboot.h`, `asm/time.h`, `linux/ioport.h`, `asm/mach-rc32434/rb.h`, `asm/mach-rc32434/pci.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `pci_reg`; the generic architecture reaches it through hooks such as `plat_mem_setup`.

## Risks
These early-boot paths execute before most debugging facilities exist, so small mistakes can stop the machine before later subsystems initialize. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/export.h`, `asm/bootinfo.h`, `asm/reboot.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
