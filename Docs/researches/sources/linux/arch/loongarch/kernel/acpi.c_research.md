# Research: sources/linux/arch/loongarch/kernel/acpi.c

## Purpose
Implements LoongArch ACPI enablement: table parsing, CPU and interrupt topology discovery, NUMA and console hints, and architecture policy around whether ACPI is active.

## Important APIs/Data Structures
Key types: `acpi_madt_core_pic`, `acpi_subtable_headers`, `acpi_madt_eio_pic`, `acpi_srat_cpu_affinity`, `acpi_srat_x2apic_cpu_affinity`. Key entry points: `early_memremap`, `early_memunmap`, `ioremap`, `ioremap_cache`, `set_cpu_present`, `set_cpu_possible`, `acpi_table_print_madt_entry`, `set_processor_mask`, `set_bit`, `for_each_possible_cpu`. Exported symbols: `acpi_disabled`, `acpi_pci_disabled`, `acpi_map_cpu`, `acpi_unmap_cpu`, `acpi_get_cpu_uid`.

## Control Flow
Main functions in this unit include `early_memremap`, `early_memunmap`, `ioremap`, `ioremap_cache`, `set_cpu_present`, `set_cpu_possible`, `acpi_table_print_madt_entry`, `set_processor_mask`, `set_bit`, `for_each_possible_cpu`. The file first exposes ACPI on/off policy variables and mapping helpers, then parses MADT/SRAT/SPCR-style tables to discover CPUs, interrupt topology, NUMA placement, and console hints before later platform code consumes that state. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_SMP`, `CONFIG_SUSPEND`, `CONFIG_ACPI_BGRT`, `CONFIG_ACPI_NUMA`, `CONFIG_NR_CPUS`, `CONFIG_ACPI_HOTPLUG_CPU`.

## Dependencies
Direct dependencies visible in this file include `linux/init.h`, `linux/acpi.h`, `linux/efi-bgrt.h`, `linux/export.h`, `linux/irq.h`, `linux/irqdomain.h`, `linux/memblock.h`, `linux/of_fdt.h`, `linux/serial_core.h`, `asm/io.h`. Important configuration gates are `CONFIG_SMP`, `CONFIG_SUSPEND`, `CONFIG_ACPI_BGRT`, `CONFIG_ACPI_NUMA`, `CONFIG_NR_CPUS`, `CONFIG_ACPI_HOTPLUG_CPU`.

## Integration Points
Integration is explicit through exported symbols `acpi_disabled`, `acpi_pci_disabled`, `acpi_map_cpu`, `acpi_unmap_cpu`, `acpi_get_cpu_uid`, which other kernel units can bind to directly. It integrates firmware-discovered platform data into later generic subsystems such as memblock, irqchip, topology, serial/console, sysfb, and NUMA handling.

## Risks
Firmware-provided tables are only as trustworthy as the platform, so parser assumptions and fallback behavior must tolerate malformed or partial inputs. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SMP`, `CONFIG_SUSPEND`, `CONFIG_ACPI_BGRT`, `CONFIG_ACPI_NUMA`, `CONFIG_NR_CPUS`, `CONFIG_ACPI_HOTPLUG_CPU`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
