# Research: sources/linux/arch/mips/rb532/prom.c

## Purpose
Translates firmware arguments into Linux boot state such as command line, RAM sizing, or machine identification. The implementation is organized around entry points like `match_tag`, `tag2ul`, `prom_setup_cmdline`, `prom_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `match_tag`, `tag2ul`, `prom_setup_cmdline`, `prom_init`. important local structures include `resource`. exported symbols include `idt_cpu_freq`.

## Control Flow
Generic MIPS hook functions present here include `prom_init`. The main path runs very early: firmware data is parsed, platform globals are initialized, and generic MIPS hooks are populated before later initcalls depend on them.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/mm.h`, `linux/export.h`, `linux/string.h`, `linux/console.h`, `linux/memblock.h`, `linux/ioport.h`, `asm/bootinfo.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `idt_cpu_freq`; the generic architecture reaches it through hooks such as `prom_init`.

## Risks
These early-boot paths execute before most debugging facilities exist, so small mistakes can stop the machine before later subsystems initialize. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/mm.h`, `linux/export.h`, `linux/string.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
