# Research: sources/linux/arch/mips/include/asm/mach-loongson64/boot_param.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.
In practice this file is the firmware-to-kernel handoff schema for Loongson64 boot parameters, memory topology, UARTs, sensors, IRQ routing, and board device tables.

## Important APIs/Data Structures
Key structures: `struct efi_memory_map_loongson`, `struct mem_map`, `struct efi_cpuinfo_loongson`, `struct uart_device`, `struct sensor_device`, `struct system_loongson`, `struct irq_source_routing_table`, `struct interface_info`.
Named enums: `enum loongson_cpu_type`, `enum loongson_bridge_type`.
Declared or inline entry points: `ls7a_early_config()`, `rs780e_early_config()`, `virtual_early_config()`.
Representative macros/constants: `__ASM_MACH_LOONGSON64_BOOT_PARAM_H_`, `SYSTEM_RAM_LOW`, `SYSTEM_RAM_HIGH`, `SYSTEM_RAM_RESERVED`, `PCI_IO`, `PCI_MEM`, `LOONGSON_CFG_REG`, `VIDEO_ROM`, `ADAPTER_ROM`, `ACPI_TABLE`, `SMBIOS_TABLE`, `UMA_VIDEO_RAM`.
Direct dependencies pulled in by the header: `linux/types.h`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.
Consumers must respect `__packed` layout and version fields because the data crosses firmware boundaries and can outlive kernel source assumptions.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
