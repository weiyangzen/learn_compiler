# Research: sources/linux/arch/mips/ralink/of.c

## Purpose
Handles early device-tree based platform remapping and memory setup for the Ralink boot path. The implementation is organized around entry points like `mtmips_of_remap_node`, `ralink_of_remap`, `plat_mem_setup`, `plat_of_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `mtmips_of_remap_node`, `ralink_of_remap`, `plat_mem_setup`, `plat_of_setup`. exported symbols include `rt_sysc_membase`.

## Control Flow
Entry into the file is visible through init hooks such as `arch_initcall(plat_of_setup)`. Generic MIPS hook functions present here include `plat_mem_setup`. The main path runs very early: firmware data is parsed, platform globals are initialized, and generic MIPS hooks are populated before later initcalls depend on them.

## Dependencies
Direct dependencies include `linux/io.h`, `linux/clk.h`, `linux/export.h`, `linux/init.h`, `linux/sizes.h`, `linux/of_fdt.h`, `linux/kernel.h`, `linux/memblock.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `arch_initcall(plat_of_setup)`; cross-file linkage is provided by exported symbols `rt_sysc_membase`; the generic architecture reaches it through hooks such as `plat_mem_setup`.

## Risks
These early-boot paths execute before most debugging facilities exist, so small mistakes can stop the machine before later subsystems initialize. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/io.h`, `linux/clk.h`, `linux/export.h`, `linux/init.h`, plus init-hook registration through `arch_initcall(plat_of_setup)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
