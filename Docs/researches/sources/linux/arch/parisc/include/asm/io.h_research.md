# Research: sources/linux/arch/parisc/include/asm/io.h

## Purpose
Architecture header that defines PARISC MMIO/PIO accessors, address translation helpers, and I/O mapping interfaces.

## Important APIs/Data Structures
Defined inline/local routines: `isa_bus_to_virt`, `isa_virt_to_bus`, `gsc_readb`, `gsc_readw`, `gsc_readl`, `gsc_readq`, `gsc_writeb`, `gsc_writew`, `gsc_writel`, `gsc_writeq`. Important macros/constants: `virt_to_phys`, `phys_to_virt`, `ioremap_prot`, `ioremap_wc`, `pci_iounmap`, `inb_p`, `inw_p`, `inl_p`, `outb_p`, `outw_p`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `CONFIG_PCI`, `CONFIG_EISA`.

## Dependencies
Direct include dependencies: `linux/types.h`, `linux/pgtable.h`, `asm-generic/io.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_PCI`, `CONFIG_EISA`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT`, `CONFIG_PCI`, `CONFIG_EISA` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
