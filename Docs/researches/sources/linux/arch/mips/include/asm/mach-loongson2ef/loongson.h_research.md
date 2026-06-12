# Research: sources/linux/arch/mips/include/asm/mach-loongson2ef/loongson.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct cpufreq_frequency_table`.
Declared or inline entry points: `bonito_irq_init()`, `mach_prepare_reboot()`, `mach_prepare_shutdown()`, `mach_prom_init_machtype()`, `prom_init_memory()`, `prom_init_machtype()`, `prom_init_env()`, `prom_init_loongson_uart_base()`, `prom_init_uart_base()`, `bonito_irqdispatch()`.
Representative macros/constants: `__ASM_MACH_LOONGSON2EF_LOONGSON_H`, `delay`, `LOONGSON_REG`, `LOONGSON_IRQ_BASE`, `LOONGSON_FLASH_BASE`, `LOONGSON_FLASH_SIZE`, `LOONGSON_FLASH_TOP`, `LOONGSON_LIO0_BASE`, `LOONGSON_LIO0_SIZE`, `LOONGSON_LIO0_TOP`, `LOONGSON_BOOT_BASE`, `LOONGSON_BOOT_SIZE`.
Direct dependencies pulled in by the header: `linux/io.h`, `linux/init.h`, `linux/irq.h`, `linux/cpufreq.h`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
