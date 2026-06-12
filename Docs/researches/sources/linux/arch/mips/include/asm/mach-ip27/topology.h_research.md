# Research: sources/linux/arch/mips/include/asm/mach-ip27/topology.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.
This topology header selects or augments NUMA/SMP topology descriptions consumed by scheduler and memory locality code for the platform.

## Important APIs/Data Structures
Key structures: `struct cpuinfo_ip27`, `struct pci_bus`.
Declared or inline entry points: `pcibus_to_node()`.
Representative macros/constants: `_ASM_MACH_TOPOLOGY_H`, `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, `node_distance`.
Direct dependencies pulled in by the header: `asm/sn/types.h`, `asm/mmzone.h`, `asm-generic/topology.h`.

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
