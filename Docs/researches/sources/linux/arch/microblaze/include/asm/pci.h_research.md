# Research: sources/linux/arch/microblaze/include/asm/pci.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/pci.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Based on powerpc version

## Important APIs/Data Structures
Primary declared types: file. Declared entry points/helpers: pci_domain_nr, pci_proc_domain, xilinx_pci_init. Macro surface: __ASM_MICROBLAZE_PCI_H, PCIBIOS_MIN_IO, PCIBIOS_MIN_MEM, pcibios_assign_all_busses, HAVE_PCI_MMAP, ARCH_GENERIC_PCI_MMAP_RESOURCE.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as pci_domain_nr, pci_proc_domain, xilinx_pci_init. Compile-time flow is shaped by macros like __ASM_MICROBLAZE_PCI_H, PCIBIOS_MIN_IO, PCIBIOS_MIN_MEM, pcibios_assign_all_busses, HAVE_PCI_MMAP, ARCH_GENERIC_PCI_MMAP_RESOURCE, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/types.h>, #include <linux/slab.h>, #include <linux/string.h>, #include <linux/dma-mapping.h>, #include <linux/pci.h>, #include <linux/scatterlist.h>, #include <asm/io.h>, #include <asm/pci-bridge.h>. Externally provided symbols referenced here: extern int pci_domain_nr(struct pci_bus *bus), extern int pci_proc_domain(struct pci_bus *bus). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably pci_domain_nr, pci_proc_domain, xilinx_pci_init.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
