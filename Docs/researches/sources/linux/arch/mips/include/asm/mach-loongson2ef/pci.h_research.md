# Research: sources/linux/arch/mips/include/asm/mach-loongson2ef/pci.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct pci_ops`.
Representative macros/constants: `__ASM_MACH_LOONGSON2EF_PCI_H_`, `LOONGSON_PCI_IO_START`, `LOONGSON_CPU_MEM_SRC`, `LOONGSON_PCI_MEM_DST`, `LOONGSON_PCI_MEM_START`, `LOONGSON_PCI_MEM_END`, `MMAP_CPUTOPCI_SIZE`.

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
