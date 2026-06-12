# Research: sources/linux/arch/microblaze/include/asm/pci-bridge.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/pci-bridge.h`. It acts as a contract consumed by C or assembly code in the same architecture area.

## Important APIs/Data Structures
Primary declared types: device_node, pci_controller, pci_bus, list_head, resource. Declared entry points/helpers: pcibios_vaddr_is_ioport, isa_vaddr_is_ioport. Macro surface: _ASM_MICROBLAZE_PCI_BRIDGE_H.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as pcibios_vaddr_is_ioport, isa_vaddr_is_ioport. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_PCI_BRIDGE_H, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/pci.h>, #include <linux/list.h>, #include <linux/ioport.h>. Externally provided symbols referenced here: extern struct list_head hose_list, extern int pcibios_vaddr_is_ioport(void __iomem *address). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably pcibios_vaddr_is_ioport, isa_vaddr_is_ioport.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
