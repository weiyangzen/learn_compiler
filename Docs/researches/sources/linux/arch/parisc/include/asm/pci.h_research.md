# Research: sources/linux/arch/parisc/include/asm/pci.h

## Purpose
Architecture header that defines PARISC PARISC PCI host bridge, DMA, and resource translation interfaces.

## Important APIs/Data Structures
Named structures: `struct pci_hba_data`, `struct pci_bus`, `struct resource`, `struct ioc`, `struct pci_port_ops`, `struct pci_bios_ops`. Defined inline/local routines: `pcibios_register_hba`. Important macros/constants: `PCI_MAX_BUSSES`, `pci_post_reset_delay`, `DINO_MAX_LMMIO_RESOURCES`, `HBA_NAME_SIZE`, `HBA_PORT_SPACE_BITS`, `HBA_PORT_BASE`, `HBA_PORT_SPACE_SIZE`, `PCI_PORT_HBA`, `PCI_PORT_ADDR`, `PCI_F_EXTEND`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `CONFIG_PCI`.

## Dependencies
Direct include dependencies: `linux/scatterlist.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_PCI`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `CONFIG_64BIT`, `CONFIG_PCI` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
