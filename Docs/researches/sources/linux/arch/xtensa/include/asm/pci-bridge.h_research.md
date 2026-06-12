# Research: sources/linux/arch/xtensa/include/asm/pci-bridge.h

## Purpose
Defines Xtensa PCI bridge helper interfaces and resource/window data structures for platform PCI setup.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `pciauto_bus_scan`, `int`.
- Important data structures mentioned here include `struct device_node`, `struct pci_controller`, `struct pci_space`, `struct pci_bus`, `struct pci_ops`, `struct resource`, `struct pci_dev`.
- Important macros/constants include `_XTENSA_PCI_BRIDGE_H`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.

## Dependencies
- Dependencies are mostly implicit in the surrounding Xen or Xtensa architecture subset and the toolchain that consumes this file.

## Integration Points
- Integration happens through declarations and constants consumed by adjacent architecture-specific source files.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Compile-time behavior is steered by local macros such as `_XTENSA_PCI_BRIDGE_H`.
