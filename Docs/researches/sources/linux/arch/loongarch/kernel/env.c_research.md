# Research: sources/linux/arch/loongarch/kernel/env.c

## Purpose
Builds LoongArch board/environment metadata from firmware or device-tree inputs and exports it to later kernel subsystems and sysfs.

## Important APIs/Data Structures
Key types: `loongson_system_configuration`, `clk`, `device_node`, `kobject`, `kobj_attribute`. Key entry points: `set_bit`, `clear_bit`, `strscpy`, `early_memunmap`, `of_node_put`, `clk_put`, `sysfs_create_file`. Exported symbols: `loongson_sysconf`.

## Control Flow
Main functions in this unit include `set_bit`, `clear_bit`, `strscpy`, `early_memunmap`, `of_node_put`, `clk_put`, `sysfs_create_file`. Initialization hooks visible in-file are `arch_initcall(init_cpu_fullname);`; `late_initcall(fdt_cpu_clk_init);`; `late_initcall(boardinfo_init);`. The file harvests firmware/device-tree environment data early, stores the normalized board/system configuration in global state, then exposes later init and sysfs views such as CPU fullname or board info.

## Dependencies
Direct dependencies visible in this file include `linux/acpi.h`, `linux/clk.h`, `linux/efi.h`, `linux/export.h`, `linux/memblock.h`, `linux/of_clk.h`, `asm/early_ioremap.h`, `asm/bootinfo.h`, `asm/loongson.h`, `asm/setup.h`.

## Integration Points
Integration is explicit through exported symbols `loongson_sysconf`, which other kernel units can bind to directly. The file also hooks into boot through `arch_initcall(init_cpu_fullname);`; `late_initcall(fdt_cpu_clk_init);`; `late_initcall(boardinfo_init);`. It integrates firmware-discovered platform data into later generic subsystems such as memblock, irqchip, topology, serial/console, sysfb, and NUMA handling.

## Risks
Firmware-provided tables are only as trustworthy as the platform, so parser assumptions and fallback behavior must tolerate malformed or partial inputs.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Because the file registers init hooks, boot logs and init sequencing are direct validation points.
