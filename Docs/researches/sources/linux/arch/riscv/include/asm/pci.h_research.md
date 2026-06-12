# Research: sources/linux/arch/riscv/include/asm/pci.h

## Purpose
Provides RISC-V platform or firmware-facing definitions for `pci.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `pcibus_to_node`.
- Key types or ABI containers include `struct pci_bus`.
- Notable constants or macros include `_ASM_RISCV_PCI_H`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `cpumask_of_pcibus`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `pcibus_to_node` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_PCI`, `CONFIG_NUMA` select variants.

## Dependencies
- Explicit includes: `linux/types.h`, `linux/slab.h`, `linux/dma-mapping.h`, `asm/io.h`, `asm-generic/pci.h`.
- Compile-time behavior is gated by `CONFIG_PCI`, `CONFIG_NUMA`.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_PCI`, `CONFIG_NUMA` is enabled and the corresponding RISC-V code paths are compiled or exercised.
