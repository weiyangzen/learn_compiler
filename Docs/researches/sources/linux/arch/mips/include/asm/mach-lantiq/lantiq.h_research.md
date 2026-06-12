# Research: sources/linux/arch/mips/include/asm/mach-lantiq/lantiq.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct irq_data`, `struct clk`.
Declared or inline entry points: `ltq_disable_irq()`, `ltq_mask_and_ack_irq()`, `ltq_enable_irq()`, `ltq_eiu_get_irq()`, `clk_activate()`, `clk_deactivate()`, `ltq_boot_select()`, `ltq_soc_type()`.
Representative macros/constants: `_LANTIQ_H__`, `ltq_r32`, `ltq_w32`, `ltq_w32_mask`, `ltq_r8`, `ltq_w8`, `ltq_ebu_w32`, `ltq_ebu_r32`, `ltq_ebu_w32_mask`, `IOPORT_RESOURCE_START`, `IOPORT_RESOURCE_END`, `IOMEM_RESOURCE_START`.
Direct dependencies pulled in by the header: `linux/irq.h`, `linux/device.h`, `linux/clk.h`.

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
