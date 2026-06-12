# Research: sources/linux/arch/xtensa/include/asm/pci.h

## Purpose
Defines Xtensa PCI architecture hooks and config-space access declarations.

## Important APIs/Data Structures
- Important macros/constants include `_XTENSA_PCI_H`, `pcibios_assign_all_busses`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `HAVE_PCI_MMAP`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`, `arch_can_pci_mmap_io`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `linux/types.h`, `linux/slab.h`, `linux/scatterlist.h`, `linux/string.h`, `asm/io.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/types.h`, `linux/slab.h`, `linux/scatterlist.h`, `linux/string.h`, `asm/io.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_PCI_H`, `pcibios_assign_all_busses`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `HAVE_PCI_MMAP`.
